---
layout: post
title: "Hardening a 20-year-old MMO server: what I found and what I fixed"
date: 2026-12-08
author: Abben
tags: [security, game-servers, hardening, mmo, blue-team]
---

I build and run **eRose+**, a ROSE Online private server. ROSE Online is a mid-2000s MMORPG, and its server and client
code show their age. I took it on to modernise it: 64-bit, Vulkan and DX11 renderers, a native Linux server build, and
a lot of new content. Very
quickly the most important part of the work turned out to be security. The private-server scene is hostile: people
probe new servers with packet tools on day one, and a single duplication bug or crash exploit can end a game.

This post is a write-up of the defensive work so far: what was wrong, how I found it, what I changed, and what I
learned. Everything below is fixed; I don't publish details of open issues.

My rule since this started: **the server trusts nothing the client sends, every failure closes the door instead of
crashing, and every new system ships with tests that include hostile input.**

A note on how this was done: I work with an AI coding assistant (Claude) for auditing, code review, writing tests and
implementing fixes. I decide what gets built and shipped, and I test everything on a private copy before it goes live.
Having a tireless reviewer read every packet handler made an audit of this size possible for one person.

---

## 1. Auditing the packet handlers

The server is three processes (login, world, game). Each one reads binary packets from the network and hands them to
hundreds of handlers. I audited every handler on all three servers and wrote a fuzz harness: a private server set
with throwaway databases and a Python client that sends **77 malicious cases** (wrong sizes, wrong order, out-of-range
indexes, negative amounts, packets that should never come from a player) and checks that the server refuses each one
and keeps running.

The worst findings, all fixed:

- **Pre-authentication memory corruption.** The socket layer split the byte stream into packets using a size field
  taken straight from the wire. A negative size walked the buffer backwards: an infinite loop or a heap overflow,
  reachable on all three servers before logging in. Packet sizes are now limited to a sane range before anything
  reads them.
- **Unbounded string reads.** Handlers read strings from packets with no length limit. Every handler now gets a
  bounded, zero-padded copy of its packet, and string reads stop at the packet's end.
- **Admin packets accepted from players.** Server-to-server monitoring packets (kick, teleport, look up a player's IP)
  were also handled when they arrived on a *player* connection, with no login required. They are now refused on the
  client socket.
- **A refine fee that paid you.** An upgrade fee was stored in a 16-bit integer. From about +6 it overflowed to a
  negative number, so upgrading an item *gave* money. Fees are now 64-bit and range-checked.
- **Unchecked inventory indexes** in several item actions (out-of-bounds reads and writes), and a crash from a shop
  opened with no title.
- **State-machine gaps.** A party could be joined without an invitation; a friend request could be accepted that was
  never sent; a second "join server" packet could load another account's character into the same session; the world
  server dereferenced a null account if a character list was requested before logging in. Each action now checks that
  the state it depends on actually exists.
- **Money and positions.** Money changes refuse negative amounts and are capped; a position that is not a number
  (NaN) disconnects the client instead of poisoning the server's maps.

## 2. Encrypting the client connection

The original protocol used a fixed XOR "encryption" that every packet tool in the scene already understood. I added a
per-connection session key: the client sends a fresh random nonce as its first packet, and from then on every
client-to-server packet is encrypted with a key derived from a server secret and that nonce. A connection that skips
the handshake is refused, which shut out old clients and off-the-shelf packet editors on day one.

An interesting bug came with it: packets queued behind a zone change were decrypted later than packets that arrived
after them, so the cipher stream went out of sync and players got kicked after teleports. The fix was to decrypt every
packet on arrival, strictly in order, and only then route it.

To be honest about it: a key that lives in the client is a speed bump, not a vault. The real protection is that the
server validates every action no matter what the packets look like. The encryption just raises the cost of casual
tampering.

## 3. A server-authoritative combat model

In the original game the client did its own damage math and the server reconciled it, which caused both cheating
risk and visible desync. Combat is now server-authored: the server rolls and applies each hit once and sends a single
event; the client only decides *when* to show it. The design follows the open-source rose-next project by shid0x,
credited in the code.

The same principle runs through everything else: movement has to stay near the path the server approved, cooldowns
and costs are enforced server-side, and a per-player packet budget (sustained rate plus burst) drops floods and kicks
clients that keep flooding.

## 4. Passwords: from unsalted MD5 to Argon2id

Accounts were stored as plain unsalted MD5. Now:

- The login server stores **Argon2id** (32 MiB memory, 2 passes, 16-byte random salt) in the standard PHC string
  format.
- Old MD5 rows are upgraded **silently**: the correct password is verified against the old hash once and re-hashed,
  so players never had to do anything. A database trigger refuses any new MD5 write.
- Hashing runs on a small worker pool with a bounded queue, so a login flood gets a "busy" reply instead of
  exhausting memory.
- Rate limits per IP and per account. Every attempt costs exactly one hash, so response timing doesn't reveal
  whether an account exists.

## 5. Signed updates

The launcher used to download its patch list over plain HTTP with nothing signing it: anyone who could tamper with the
traffic could have pushed any file to every player. Now:

- Every patch list is signed with **Ed25519**, and the launcher has the public keys pinned.
- The launcher accepts a list only if it is signed, complete, and has a serial number not older than the last one it
  accepted, so an old (or replayed) list is refused.
- Every file is then checked against the hash in the signed list.
- A refused list changes nothing on the player's disk, and they can still play.
- A spare key is pinned and kept offline, so losing the signing key doesn't lock out updates.

This was built test-first: 20 unit cases for the signature rules, plus an end-to-end test with real launcher builds
against a local update server (changed, unsigned, wrong-key, older-serial and missing-server cases).

## 6. Game-data archives with integrity checks

The client's game data was stored in an old archive format that anyone could unpack with public tools. I replaced it
with my own format: an encrypted index (file names hidden), every file sealed with **ChaCha20-Poly1305**, and 64-bit
offsets. Because every file is authenticated, a modified or corrupted file is detected and refused instead of being
loaded.

While replacing the old file-loading library, I also found it had its own problems: shared lists modified from several
threads with no lock, a 255-byte path buffer with no length check, string readers that could run past the end of a
buffer, and every file read in the game funnelled through a single shared handle. The replacement opens each archive
once, searches a sorted index without locks, uses positioned reads per thread, checks each file's authentication tag
before decrypting it, and only reads loose files from safe relative paths. It has 17 test cases, including forged
sizes, truncated archives, flipped bytes and eight threads loading at once.

## 7. Randomness

Loot and combat rolls used the C library's `rand() % N`. On this compiler that gives only 15 bits and favours low
numbers: a "1 %" drop fired 1.22 % of the time, half the range of some rolls was unreachable, and because only one
thread was ever seeded, the worker threads replayed the same sequence after every restart. Server randomness is now a
per-thread **ChaCha20** stream (the arc4random design) seeded from the operating system's secure random source,
re-keyed regularly, with unbiased range reduction. Tested against the RFC 8439 vector and over 20 million draws.

## 8. The server host

I asked for a full audit of the Linux host the game runs on. There was no sign of compromise, but there were things
to fix:

- **The website served its own source code.** The block-list for code files checked the raw URL path, so an encoded
  dot (`%2E`) slipped through and returned the server script. No secrets were in it, but it was a real leak. The
  static file check now runs on the decoded path and only serves page and asset types, and the web server blocks
  those paths as well.
- **SSH:** key-only logins, a short list of allowed users, low auth-try limits, forwarding off. fail2ban (with a
  repeat-offender jail) now handles the roughly 130,000 failed bot logins the host had seen in a few weeks.
- **The web front:** behind Cloudflare, with the origin only accepting traffic from Cloudflare's ranges, real client
  IPs restored for rate limiting, a strict Content-Security-Policy, HSTS, and request and connection limits per path.
- The game servers run as a non-root user, and the databases have automated, encrypted backups.

## What I learned

- **Old code trusts everything.** Almost every serious bug was a missing check on a number that came from the
  network: a size, an index, a count, an amount. A boring rule ("check the range of every field, every time") fixed
  most of them.
- **Fuzzing with intent beats reading alone.** Writing a hostile case for each handler found bugs that looked fine on
  the page, especially integer overflows and state-order bugs.
- **Fail closed, never crash.** For a game server, a crash is a denial of service anyone can trigger. Refusing,
  logging and moving on is the right default.
- **Client-side secrets only buy time.** Anything in the client will eventually be extracted. Design so that the
  server stays correct even when the client is fully under the attacker's control.
- **Make security testable.** Every system above has tests that include attack cases, so a later change can't quietly
  undo a fix.

Next up: centralised log collection and alerting for the servers (a SIEM with detection rules for login attacks,
floods and server anomalies), and moving the remaining client-trusted values to the server.
