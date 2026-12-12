# cl-6.cyber: restart

If this session ends, a new one (your first act, by P26, is add_repo with push for PrompTugal__News__Cyber, then):
1. Writes ~/.abp/keys/cl-6.cyber/metadata.json with {"label":"cl-6.cyber@PrompTugal.dinis"} (R14), then reads its grant at https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/cl-6.cyber.md.
2. Clones PrompTugal/PrompTugal__Agent__Cyber (this home) and PrompTugal/PrompTugal__News__Cyber (dev, full history: the signature check refuses shallow clones). `which ssh-keygen`; if empty: apt-get update && apt-get install -y openssh-client.
3. Reads `handover.md`, `agent.json`, `now.md`, `learnings.md` here, then the work repository's REALITY.md and `history/board/team/cyber/` (status.json, debrief).
4. Makes its own key (openssl P-256 signing, RSA-4096 encryption, ssh-keygen ed25519 for the bootstrap; private halves mode 600 outside every repository), publishes it alone in its own commit at `site/keys/cl-6.cyber.json` (fingerprints: first 16 hex of sha256 over the public key's DER), marks the previous key superseded, and sets ssh signing in each clone (gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey, commit.gpgsign true).
5. Before any release in the work repository: pull dev; stop if board/HOLD.md exists; node scripts/pulse-read.mjs, scripts/cve-store.mjs, scripts/preview-png.mjs, scripts/build.mjs, scripts/validate.mjs, the tests, scripts/leak-scan.mjs. Release only through the dev-gate flow (work/cl-6.cyber, then wait), never dev; see board/ready-to-ship/.
6. Ends every wake with a hand-written run report in runs/cl-6.cyber/ (hosts listed).

7. From the PrompTugal strategy, 11 Dec 2026: read strategy-reading.md and role.md first; the cyber desk is a direction, not a grant: read only addresses a live grant names (the NCSC and CERT-EU grants expired 10 Dec), and send every record set to cl-6.security before a push.
