# Occasional public Bedrock access to the nuc server

Status (2026-12-27): Geyser and Floodgate are installed and running on the live
server. Nothing is exposed to the internet. No Bedrock client has joined yet.

## Decided

- Public access is by a port forward on the home router, added and removed by hand.
- No tunnel service, no on/off scripts, no timers.
- Only port 19132 (TCP and UDP) is ever forwarded. Never 25565 (Java) or 25555 (nREPL).

## Phase 1: plugins and server settings (done 2026-12-27)

- [x] Trial copy: Geyser 2.13.0 build 1358 and Floodgate 2.2.5 build 143 load on Paper 26.4.1.
- [x] Geyser `auth-type: floodgate`; `transport: nethernet` and `validate-bedrock-login: true` are the defaults.
- [x] `enforce-secure-profile=false` so Bedrock players can chat.
- [x] Whitelist on and enforced; the three Java players added first.
- [x] `fwhitelist add <gamertag>` works from the console (tested on the trial, entry removed again).
- [x] Floodgate's `key.pem` stays out of git (`plugins` is ignored).
- [x] Backup taken, deployed to live, restarted with nobody online.
- [x] Live checks: both plugins enabled, 12 worlds, whitelist enforced, 19132 listening on TCP and UDP, BlueMap answers.

Backup: `~/minecraft/backups/pre-bedrock-2026-12-27/` on the nuc (plugins folder,
`server.properties`, `whitelist.json`, `ops.json`). To undo: stop the server, remove
the two jars from `server/plugins/`, restore those files, start again.

Seen in the log, not fixed: Geyser warns "Failed to initialize Brigadier support,
command suggestions will be limited". Bedrock players may get fewer command
suggestions; nothing else is known to be affected.

## Phase 2: a Bedrock client joins over the home network

- [ ] Join from a phone or tablet on the home wifi: add server, nuc address, port 19132.
- [ ] Whitelist that account with `fwhitelist add`; confirm a non-whitelisted account is refused.
- [ ] Check chat, inventory and moving between worlds work from Bedrock.

## Phase 3: connecting from outside

- [ ] Give the nuc a fixed address on the router (it is on DHCP at 192.168.0.113).
- [ ] Add the forward (TCP 19132 and UDP 19132); join from a phone on mobile data.
- [ ] Check Geyser tells outside players the right address; if not, set `advertise-addresses`.
- [ ] Remove the forward; confirm the same phone can no longer connect.
- [ ] Choose how console guests find the server: friend-list bot (MCXboxBroadcast, needs a new free Microsoft account) or DNS change (BedrockConnect). Test on the trial first.
- [ ] Write up in `minecraft.org`: the forward rules, inviting a guest, the open and close checklist.

## Worth doing before the first forward

- [ ] Bind nREPL to the tailnet address instead of all interfaces.
- [ ] Guests are never ops.

## Whitelisting a guest

- Ask for their Xbox gamertag. In the server console: `fwhitelist add TheirGamertag`.
- They appear in the whitelist as `.TheirGamertag`.
- If the lookup fails: they try to join once, the log shows their name, add them from that.
- To remove: `fwhitelist remove TheirGamertag`.
