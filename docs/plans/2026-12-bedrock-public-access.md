# Occasional public Bedrock access to the nuc server

Status (2026-12-27): Java players can join from outside the tailnet through a router
port forward, checked by Microsoft login and the whitelist. Geyser and Floodgate are
installed and running, but no Bedrock client has joined yet.

## Decided

- Public access is by a port forward on the home router, added and removed by hand.
- No tunnel service, no on/off scripts, no timers.
- For Bedrock guests only port 19132 (TCP and UDP) is forwarded. 25555 (nREPL) is never forwarded.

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

## Phase 1b: Java logins checked by Microsoft (done 2026-12-27)

- [x] `online-mode=true`, so a Java player must sign in with a real Minecraft account.
- [x] The three players' files and list entries moved from offline IDs to their Microsoft account IDs
      (player data, stats, advancements, Multiverse-Inventories, ops, whitelist).
- [x] Live checks: online mode on, whitelist and ops list show the three names under the new IDs.
- [x] `idpx2M7EJCqbR` logged in under its new ID, over the tailnet and from outside.
- [ ] `mineccroft` and `Creeper80HD` log in; all three confirm inventory, op rights and position are intact.
- [ ] Tamed animals and anything else in the worlds owned by an old ID were not moved; check pets still obey.

## Phase 1c: Java from outside the tailnet (done 2026-12-27)

- [x] FRITZ!Box port sharing rule: TCP 25565 to the nuc (Internet > Permit Access > Port Sharing).
- [x] From outside: the port connects, and a real client logged in with a whitelisted account.
- [x] From outside: a client claiming a whitelisted name without a Microsoft sign-in is stopped
      at the identity check. Same for an unknown name.
- [x] From outside: nREPL 25555, BlueMap 8676, RCON 25575 and SSH 22 refuse connections.
- [ ] Not proven: a real account that is not on the whitelist is refused (no spare account to try).
- [ ] Ports 80 and 443 on the home address answer from outside; find out what serves them.
- To invite a Java guest: `whitelist add <name>` in the server console, then enable the rule.
- Disable the rule in the FRITZ!Box when the session is over.

Backup: `~/minecraft/backups/pre-online-mode-2026-12-27/` on the nuc, with the script used
(`migrate_uuids.py`). To undo: stop the server, unpack `player-data.tar.gz` over `server/`,
start again.

## Phase 2: a Bedrock client joins over the home network

- [ ] Join from a phone or tablet on the home wifi: add server, nuc address, port 19132.
- [ ] Whitelist that account with `fwhitelist add`; confirm a non-whitelisted account is refused.
- [ ] Check chat, inventory and moving between worlds work from Bedrock.

## Phase 3: connecting from outside

- [ ] Give the nuc a fixed address on the router (it is on DHCP at 192.168.0.113).
- [x] TCP 19132 forwarded and connects from outside. UDP 19132 not yet tested.
- [ ] Join from a Bedrock client on mobile data.
- [ ] Check Geyser tells outside players the right address; if not, set `advertise-addresses`.
- [ ] Remove the forward; confirm the same phone can no longer connect.
- [ ] Write up in `minecraft.org`: the forward rules, inviting a guest, the open and close checklist.

## Phase 4: Switch and Xbox guests find the server

**Abandoned 2026-12-28.** Switch players need a paid Nintendo Switch Online membership for
any online play, which we don't have. The bot was shut down and its files moved to
`server/old-things/switch-bot/` on the nuc (jar, config and its saved sign-in). To bring it
back, move both back into `plugins/Geyser-Spigot/extensions/` and restart. The steps below
are kept as a record.

Consoles cannot add a server by address. The DNS route (BedrockConnect) is out: its own
README says it is not working as of Bedrock 26.70. So the route is the friend-list bot,
MCXboxBroadcast, a Geyser extension. Its README suggests a throwaway account, because it
imitates parts of a client and that may be against Microsoft's terms.

- [x] MCXboxBroadcast build 167 (supports Bedrock 26.70) downloaded and checksum matched.
- [x] Trial copy: the extension loads under Geyser 2.13.0 and asks for a Microsoft sign-in.
- [x] New Microsoft account made for the bot. Its gamertag is `WavierPoet2293`.
- [x] Installed on live (`plugins/Geyser-Spigot/extensions/`), restarted with nobody online (2026-12-28).
- [x] Bot signed in; log says the Xbox LIVE session was created. If the code expires, `mcxboxbroadcast restart` in the console gives a new one.
- [ ] Check `remote-address` in the extension's `config.yml`; it is `auto`, set the home address if guests are sent to the wrong place.
- [ ] Forward TCP and UDP 19132. A guest adds the bot's gamertag as a friend and joins from the Friends tab.
- [ ] `fwhitelist add` the guest's gamertag first, or they are refused.
- Switch players need a paid Nintendo Switch Online membership to join; Minecraft on the Switch says so (seen 2026-12-28). They also sign in to a Microsoft account inside Minecraft.
- [ ] Not known yet: whether the bot account must own Minecraft.

## Worth doing before the first forward

- [ ] Bind nREPL to the tailnet address instead of all interfaces.
- [ ] Guests are never ops.

## Whitelisting a guest

- Ask for their Xbox gamertag. In the server console: `fwhitelist add TheirGamertag`.
- They appear in the whitelist as `.TheirGamertag`.
- If the lookup fails: they try to join once, the log shows their name, add them from that.
- To remove: `fwhitelist remove TheirGamertag`.
