## Telemetry & Attack Simulation

### Attack 1 — SSH Brute-Force (T1110.001)
```
2026-12-06T20:57:16.273767-03:00 ffb051f304b2 sshd-session[2257]: Failed password for invalid user fakeuser from ::1 port 41332 ssh2
2026-12-06T20:57:21.230568-03:00 ffb051f304b2 sshd-session[2257]: Failed password for invalid user fakeuser from ::1 port 41332 ssh2
2026-12-06T20:57:25.008064-03:00 ffb051f304b2 sshd-session[2257]: Failed password for invalid user fakeuser from ::1 port 41332 ssh2
```

### Attack 2A — Local Account Creation (T1136.001)
```
2026-12-06T21:02:11.034393-03:00 ffb051f304b2 useradd[2287]: new group: name=backdoor_admin, GID=1001
2026-12-06T21:02:11.034602-03:00 ffb051f304b2 useradd[2287]: new user: name=backdoor_admin, UID=1001, GID=1001, home=/home/backdoor_admin, shell=/bin/sh, from=/dev/pts/2
```

### Attack 2B — Crontab Persistence (T1053.003)
- Modified `/etc/crontab` with `* * * * * root /tmp/beacon.sh`

- Enabled real-time FIM (`realtime="yes" report_changes="yes"`) in `ossec.conf`

- Triggered Wazuh Rule `550` (Level 7 — Integrity checksum changed)