# Suspected Interview-Repo Scam: Immediate Response Checklist

If someone claims a take-home repo contains malicious scripts (or you executed an untrusted repo), treat it as a potential compromise.

## 1) Immediate containment
1. Disconnect the affected machine from the internet.
2. Do not keep using terminal, browser, password manager, or wallet extensions on that machine.
3. If the machine was personal/work-critical, move to a known-clean device for account recovery.

## 2) High-priority account protection
1. Change passwords from a clean device for: email, GitHub, LinkedIn, cloud providers, banking, and password manager.
2. Revoke active sessions/tokens (GitHub PATs, SSH keys, npm tokens, cloud API keys, CI/CD secrets).
3. Rotate all secrets stored in shell profiles, `.env` files, and repository secrets.
4. Enable/reconfirm MFA everywhere.

## 3) Crypto/web3-specific containment
1. Assume wallet compromise if private keys/seed phrase touched the affected system.
2. Move funds to a fresh wallet created on a clean device.
3. Revoke suspicious token approvals and dApp connections.
4. Replace any leaked RPC keys, program authorities, or signing keys.

## 4) Host forensics (optional but recommended)
1. Preserve evidence first: shell history, suspicious scripts, logs, and process lists.
2. Look for common persistence points: shell startup files, cron jobs, LaunchAgents/systemd services, VS Code tasks/extensions.
3. If compromise is likely, reimage the machine rather than trying to “clean” in place.

## 5) Reporting and communication
1. Report the suspicious account/repo to the platform where contact occurred.
2. Notify collaborators if shared org/repo credentials may have been exposed.
3. Keep a timeline (what ran, when, and what credentials were present).

## 6) For this repository context
- This repo itself has security and architecture weaknesses (state validation gaps, weak SoC), but that is separate from proving malware execution.
- A malicious repo typically abuses install hooks (`preinstall/postinstall`), startup scripts, IDE tasks, or copied shell commands.

## 7) Quick decision guide
- If you executed unknown install/build scripts: treat as **high risk** and rotate credentials immediately.
- If you only viewed files and never ran scripts/commands: risk is lower, but still review account activity.
