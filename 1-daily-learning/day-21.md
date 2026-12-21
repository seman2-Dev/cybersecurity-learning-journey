# Daily Learning Log — Day 21

**Date:** 2026-12-22
**Platform:** TryHackMe
**Day:** Day 21
**Rooms Completed Today:** 1
**Current Streak:** 21 Days 🔥

---

## 🕐 Today's Activities

| Room | Category | Status |
| :--- | :--- | :--- |
| AoC 2026 — Day 21: Top of the Stairs | Linux Privilege Escalation / SOC | ✅ Completed |

---

## 🎯 What I Learned

### Linux Privilege Escalation Concepts

- **Foothold ≠ Ownership:** Low-privilege SSH access (`bandit-hunter`) ≠ root access.
- **Vertical PrivEsc:** Ordinary user → root.
- **UID 0** = `root` (all-powerful Linux account).
- **SUID mechanism:** SUID binary runs with the file **owner's** privileges. Example: `-rwsr-xr-x` on `/usr/bin/passwd`.
- **Enumeration first:** `id`, `sudo --version`, `sudo -l`, `sudo --help`.

### CVE-2025-32463 — `sudo --chroot` Flaw

- **Vulnerability:** `sudo` resolves paths **before** policy check when using `-R` / `--chroot`.
- **Exploit chain:**
  1. Create fake root directory (`woot/`)
  2. Place malicious `nsswitch.conf` inside it
  3. Build rogue shared object (`library.c` → `libnss_*.so.2`)
  4. Trigger via `sudo -R woot woot`
  5. `sudo` loads attacker's `.so` as root → root shell
- **Affected range:** `sudo 1.9.15p5` (vulnerable) — Task 3 confirmed.
- **Fixed version:** `1.9.17p1`.
- **Defense:**
  - Patch `sudo` to `1.9.17p1`
  - Least privilege (user had no sudo policy but still exploited)
  - Monitor for `sudo -R` / `--chroot` usage
  - Asset inventory of critical binaries + version tracking

---

## 🧪 Practical Answers Summary

### Task 1

- SSH foothold: `ssh bandit-hunter@MACHINE_IP` (password: `CatchMeIfYouCan`)

### Task 2

- UID 0 account: **`root`**
- Command abused by Baron Samedit: **`sudo`**
- SUID runs with privileges of file's: **`owner`**
- Moving straight up to admin account: **`vertical`**

### Task 3

- Installed sudo version: **`1.9.15p5`**
- Sudo option abused by CVE-2025-32463: **`-R`** / **`--chroot`**
- Malicious config filename: **`nsswitch.conf`**
- Fixed sudo release: **`1.9.17p1`**

### Task 4

- Ran `./exploit.sh` → prompt became `root@techo-relay:/#`
- `id` → `uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)`
- Flag: `[FILL FROM LAB — cat /root/flag.txt]`

---

## 🛠️ Commands & Steps Used

| # | Command | Purpose / Result |
| :-: | :--- | :--- |
| 1 | `ssh bandit-hunter@MACHINE_IP` | Connected to Techo's relay box |
| 2 | `ls -l /usr/bin/passwd` | Example SUID listing (`-rwsr-xr-x`) |
| 3 | `id` | `uid=1001(bandit-hunter)` — low-privilege user |
| 4 | `sudo --version` | `1.9.15p5` — vulnerable range |
| 5 | `sudo -l` | "Sorry, user bandit-hunter may not run sudo" |
| 6 | `sudo --help` | Confirmed `-R` → `--chroot` mapping |
| 7 | `nano library.c` | Viewed rogue shared object source |
| 8 | `nano exploit.sh` | Viewed exploit driver |
| 9 | `CTRL-X` | Exited nano |
| 10 | `cd ~` | Home directory before exploit |
| 11 | `./exploit.sh` | Ran exploit; got root shell |
| 12 | `sudo -R woot woot` | Trigger command (chroot path-resolution abuse) |
| 13 | `id` | `uid=0(root)` — escalation confirmed |
| 14 | `cat /root/flag.txt` | Read root flag: `[FILL FROM LAB]` |

---

## 🛠️ Tools Used

- SSH, Linux CLI
- `sudo`, `id`, `nano`, Bash
- Room-provided: `library.c`, `exploit.sh`

---

## 💡 Key Takeaways

- **Enumeration is everything:** `sudo --version` + `sudo -l` quickly reveal the path.
- **SUID-root binary ≠ safe:** Even without sudoers privileges, a vulnerable `sudo` binary is escalation.
- **`--chroot` path resolution:** Attackers can hijack trusted configs (nsswitch.conf) to load malicious `.so` as root.
- **Patch hygiene = security control:** Version tracking of core binaries belongs in SOC/VM process.
- **Detection ideas:**
  - `sudo -R` / `--chroot` usage in audit logs
  - Unexpected `nsswitch.conf` writes
  - Shared object loads from non-standard paths by `sudo`
  - Root shell spawned by non-root users with no sudo policy

---

## 🔗 MITRE ATT&CK Mapping

- **T1548.003** — Abuse Elevation Control Mechanism: Sudo and Sudo Caching
- **T1068** — Exploitation for Privilege Escalation
- **T1574** — Hijack Execution Flow (shared object loading)

---

## 🔗 Further Learning

- TryHackMe: **Linux Privilege Escalation**
- CVE-2025-32463 write-ups
- sudo security advisories (`sudo.ws`)

---

## ✅ Progress Checklist

- [x] AoC Day 21 Completed
- [x] Notes Documented
- [x] Commands & Steps Table Added
- [x] Daily Log Updated
- [ ] Flag filled from lab
- [ ] Git Push
