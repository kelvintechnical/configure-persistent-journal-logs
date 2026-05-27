# Lab: Configure Persistent Journal Logs

**Series:** linux-ops-mastery — RHCSA Log Management
**Subjects covered:** `/var/log/journal/` vs `/run/log/journal/` (persistent vs volatile), `/etc/systemd/journald.conf`, `Storage=auto|persistent|volatile|none`, `SystemMaxUse=`, `SystemKeepFree=`, `SystemMaxFileSize=`, `journalctl --disk-usage`, `journalctl --vacuum-size=`, `journalctl --vacuum-time=`, `systemctl restart systemd-journald`, `systemd-tmpfiles --create`, `machine-id` directory layout, proving persistence with `journalctl -b -1`
**Career arcs covered:** RHCSA (Log Management objective), RHCE (Ansible-driven journald.conf templates), SRE (multi-day post-mortems), DevOps (ephemeral cloud instance log retention), AI/MLOps (preserving long training-run logs across host reboots)
**Prerequisite:** Lab "Query Logs with journalctl" — comfort with `journalctl` filter flags
**Time Estimate:** 50 to 75 minutes
**Difficulty arc:** Tasks 1–3 inspect the current setup · 4–6 enable persistence and configure size caps · 7–9 prove persistence and exercise vacuum/rotation · 10 capstone reboot proof + full cleanup

---

## Objective

Configure systemd's journal so that log entries **survive a reboot**, cap the journal's disk usage at a sensible size, and prove the configuration works by viewing the previous boot with `journalctl -b -1`. By the end of this lab you can walk into a fresh RHEL 9 host whose `/var/log/journal/` is empty, enable persistence with two commands, set `SystemMaxUse=` to 200 MB, restart `systemd-journald`, and validate the change with `journalctl --disk-usage`.

The capstone is the **reboot-proof audit trail**: persistent journals configured with a hard size cap, a deliberate reboot performed, then `journalctl -b -1` invoked to view yesterday's events. Cleanup restores the host to its pre-lab state — directory removed, journald.conf reverted, journald restarted — so the lab is fully repeatable on the same box.

This lab is the natural follow-on to "Query Logs with journalctl" — that lab taught you how to ask questions; this one ensures the answers still exist after the next power outage.

---

## Concept: Two Directories, Two Lifetimes

systemd-journald writes log records into a binary file. The **location** of that file decides whether your logs survive a reboot:

```
                ┌───────────────────────────────────┐
                │       systemd-journald            │
                │  (PID set by systemd at boot)     │
                └───────┬───────────────────────────┘
                        │
              decides at startup:
                        │
         ┌──────────────┴───────────────┐
         ▼                              ▼
 /var/log/journal/<machine-id>/    /run/log/journal/<machine-id>/
   PERSISTENT                       VOLATILE
   on a real disk                   on tmpfs (RAM)
   survives reboot                  gone at reboot
   created at install?              always present
   chosen if dir exists             chosen if dir missing
```

The decision is made by `systemd-journald` at startup, governed by **`Storage=`** in `/etc/systemd/journald.conf`:

| `Storage=` value | What journald does |
|---|---|
| `auto` *(default)* | Persistent if `/var/log/journal/` **exists**, else volatile |
| `persistent` | Always persistent; create `/var/log/journal/` if missing |
| `volatile` | Always RAM-only — even if `/var/log/journal/` exists |
| `none` | Discard all logs (forwarded to syslog only) |

The takeaway: on a default RHEL 9 install **without** `/var/log/journal/`, the journal is **volatile**, meaning every reboot deletes your audit trail. Creating the directory (or setting `Storage=persistent`) is the one-step fix.

---

## 📜 Why Persistent Journals Exist — The Story

In the early days of systemd (RHEL 7 era), the default was **volatile** because the journal was new and Red Hat didn't want to surprise admins with growing disk usage in `/var`. The reasoning was: "rsyslog already writes to `/var/log/messages` persistently; let the new binary journal be opt-in for those who want it." The downside was severe — a reboot wiped everything journald knew, and `journalctl -b -1` returned nothing. Admins who relied on `journalctl` for triage discovered the gap the morning after their first production reboot.

RHEL 8 and RHEL 9 kept the default `Storage=auto` but changed the install behavior in many minimal images to leave `/var/log/journal/` **missing** — same outcome, journal is volatile until an admin acts. Cloud images (AWS, GCP, Azure RHEL) and container base images especially ship volatile-only to keep root-volume size predictable. The fix is one of three equivalent paths: (1) `sudo mkdir -p /var/log/journal` plus a journald restart, (2) edit `Storage=persistent` in `journald.conf`, (3) deploy via Ansible / kickstart with the directory included.

The other half of this story is **size control**. A persistent journal that grows without bound is a worse problem than a volatile journal — it fills `/var`, breaks the package manager, and makes the host unbootable. `SystemMaxUse=` puts a hard ceiling on total bytes; `SystemKeepFree=` ensures a minimum amount of free space remains on the filesystem; `SystemMaxFileSize=` controls per-file rotation granularity. Set them once in `journald.conf` and the journal becomes a self-managed ring buffer — old entries vacuum out as new ones come in.

---

## 📚 Reference Table

| Goal | Command / edit |
|---|---|
| Show current usage | `journalctl --disk-usage` |
| List boots stored | `journalctl --list-boots` |
| View previous boot | `journalctl -b -1 --no-pager` |
| Enable persistence (path 1: directory) | `sudo mkdir -p /var/log/journal && sudo systemctl restart systemd-journald` |
| Enable persistence (path 2: config) | Set `Storage=persistent` in `/etc/systemd/journald.conf` |
| Apply ownership/perms cleanly | `sudo systemd-tmpfiles --create --prefix /var/log/journal` |
| Cap by size | `SystemMaxUse=200M` in `journald.conf` |
| Keep N MB free on FS | `SystemKeepFree=500M` in `journald.conf` |
| Cap per-file size | `SystemMaxFileSize=20M` in `journald.conf` |
| Force vacuum by size | `sudo journalctl --vacuum-size=100M` |
| Force vacuum by time | `sudo journalctl --vacuum-time=2weeks` |
| Force vacuum by file count | `sudo journalctl --vacuum-files=5` |
| Restart journald | `sudo systemctl restart systemd-journald` |
| Verify config applied | `journalctl --header \| head -20` |

### `journald.conf` directive reference

| Directive | Default (RHEL 9) | Typical lab value | Meaning |
|---|---|---|---|
| `Storage=` | `auto` | `persistent` | Where journald keeps logs |
| `SystemMaxUse=` | 10% of `/var` (capped 4 GB) | `200M` | Hard upper bound, all journal files combined |
| `SystemKeepFree=` | 15% of FS | `500M` | Minimum free space to preserve on `/var` |
| `SystemMaxFileSize=` | 1/8 of `SystemMaxUse=` | `20M` | Per-file rotation size |
| `SystemMaxFiles=` | `100` | `50` | Max number of rotated journal files |
| `Compress=` | `yes` | `yes` | zstd compression of archived files |
| `ForwardToSyslog=` | `no` | `no` | Mirror entries to rsyslog (Lab 103) |

> Three directives cover 95% of real configurations: `Storage=persistent`, `SystemMaxUse=`, and `SystemKeepFree=`. Memorize those three.

---

## 🎯 Career Pathway

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | "Preserve system journals" is an exam objective phrased as "Make journal entries persistent across reboots." This lab is the canonical answer in 4 commands. |
| **RHCE candidate** | Drop `journald.conf` via `ansible.builtin.copy` or `template`; restart `systemd-journald` as a handler. |
| **SRE / Platform** | Post-mortem of an incident requires multi-day journal retention; without persistence, you're forensically blind across reboots. |
| **DevOps** | Cloud images default to volatile; persistence + `SystemMaxUse=` is the standard hardening step in a base AMI. |
| **AI / MLOps** | Long training jobs span days and reboots; persistent journals preserve the trainer's status messages, OOM-killer events, and GPU-driver warnings across the entire run. |

---

## 🔧 The 10 Tasks

> Each task ends with **Switches** and **Troubleshoot** tables. Watch carefully for the **before/after** disk-usage numbers — they are the lab's most important signal.

---

### Task 1 — Inspect the starting journald state

**Purpose:** Document where the journal currently lives, how big it is, and which boots are stored, so the rest of the lab has a clean baseline.

```bash
sudo ls -ld /var/log/journal 2>/dev/null || echo "/var/log/journal does NOT exist (volatile)"
sudo ls -ld /run/log/journal 2>/dev/null
journalctl --disk-usage
journalctl --list-boots --no-pager
systemctl status systemd-journald --no-pager | head -5
```

**Human-Readable Breakdown:**
> "Hey shell, check whether `/var/log/journal/` exists. If it doesn't, print a friendly note that the journal is volatile. Same for `/run/log/journal/`, which should exist on every running RHEL host. Then ask journald how much disk it's using, list every boot session it remembers, and confirm the daemon is running. These five lines are the snapshot I'll compare against at the end of the lab."

**Reading it left to right:**
- `ls -ld DIR` → "**l**ist; **d**irectory itself, not its contents."
- `2>/dev/null` → "discard stderr if the directory is missing."
- `|| echo "..."` → "fallback message when the previous command fails."
- `journalctl --disk-usage` → "total bytes across all journal files."
- `journalctl --list-boots` → "every boot session stored (volatile journals always show only boot `0`)."
- `systemctl status systemd-journald` → "is journald running, healthy, and recent?"

**The story:** Always inspect before you change. The `ls -ld` check tells you *immediately* whether the journal is volatile or persistent — no parsing needed, no flag soup. If `/var/log/journal/` is missing, persistence is off; if it's present, persistence is on. On a freshly-installed Rocky 9 cloud image you will reliably see "volatile" — perfect lab setup state. The boot list also matters: a volatile journal shows exactly one boot (the current one), while a persistent journal shows multiple.

**Expected output:**

```
/var/log/journal does NOT exist (volatile)
drwxr-sr-x. 3 root systemd-journal 60 May 27 06:00 /run/log/journal
Archived and active journals take up 16.0M in the file system.
 0 9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70 Tue 2026-05-27 06:00:14 EDT—Tue 2026-05-27 09:15:11 EDT
● systemd-journald.service - Journal Service
     Loaded: loaded (/usr/lib/systemd/system/systemd-journald.service; static)
     Active: active (running) since Tue 2026-05-27 06:00:14 EDT; 3h 14min ago
```

**Switches**

| Token | Meaning |
|---|---|
| `ls -ld` | Directory itself, not contents |
| `--disk-usage` | Total bytes used by journal |
| `--list-boots` | Inventory of stored boots |
| `--no-pager` | Script-safe output |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Permission denied` on `/run/log/journal` | Add `sudo` to the `ls`, or `usermod -aG systemd-journal $USER` |
| `0 boots listed` | Journal storage broken — check `systemctl status systemd-journald -l` |
| Disk usage shows huge number | Journal already persistent and full; Task 8 vacuum will free it |

---

### Task 2 — Read the current `journald.conf` and identify defaults

**Purpose:** See the as-shipped configuration and identify which fields are commented out (i.e., using compiled-in defaults).

```bash
sudo cp /etc/systemd/journald.conf /etc/systemd/journald.conf.bak.$(date +%s)
ls -l /etc/systemd/journald.conf*
grep -E '^#?(Storage|SystemMax|SystemKeepFree|Compress|ForwardToSyslog)' /etc/systemd/journald.conf
sudo systemctl show systemd-journald | grep -E 'Storage|SystemMax|ConditionPathExists' | head -5
```

**Human-Readable Breakdown:**
> "Hey shell, back up `journald.conf` before I touch it — timestamped so I can keep multiple backups across lab runs. Then list the backup alongside the original. Grep for the directives I care about — and the `#` prefix means 'commented out, using built-in default.' Finally, ask systemd itself to show its effective configuration for the journald unit."

**Reading it left to right:**
- `cp ORIG ORIG.bak.$(date +%s)` → "backup with an epoch suffix; `$(date +%s)` is seconds since 1970."
- `ls -l /etc/systemd/journald.conf*` → "glob; both the original and the backup."
- `grep -E '^#?(...)'` → "extended regex; `^#?` means 'optionally starts with `#`,' so we see commented and uncommented forms."
- `systemctl show UNIT` → "dump every effective property — what systemd actually applied, including defaults."

**The story:** The `#` convention in systemd config files is a documentation feature — every line *is* the default the binary would use, prefixed with `#` so you can see it without consulting the man page. Editing means **uncommenting and changing**, not adding a new line below. Backups before edits are non-negotiable on production hosts; `cp ... .bak.$(date +%s)` is the safe idiom because two consecutive edits don't collide. Reading the file teaches the shape — `[Journal]` section, simple `Key=Value` syntax — before you start changing it.

**Expected output:**

```
-rw-r--r--. 1 root root 1014 May 27 09:30 /etc/systemd/journald.conf
-rw-r--r--. 1 root root 1014 May 27 09:30 /etc/systemd/journald.conf.bak.1748345400
#Storage=auto
#Compress=yes
#SystemMaxUse=
#SystemKeepFree=
#SystemMaxFileSize=
#ForwardToSyslog=no
Storage=auto
SystemMaxUse=infinity
```

**Switches**

| Token | Meaning |
|---|---|
| `cp` + `$(date +%s)` | Timestamped backup |
| `grep -E` | Extended regex |
| `^#?` | Optional leading `#` |
| `systemctl show` | Effective config dump |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Permission denied` on backup | `sudo cp` — only root can write to `/etc/systemd/` |
| `grep` returns nothing | Older systemd; check `man journald.conf` for current directive names |
| `systemctl show` says `Storage=auto` even when you set `persistent` | You didn't restart journald — Task 5 |

---

### Task 3 — Create the persistent journal directory

**Purpose:** The minimal, no-config-edit path to persistence — just create `/var/log/journal/`.

```bash
sudo mkdir -p /var/log/journal
sudo ls -ld /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo ls -ld /var/log/journal
sudo ls -la /var/log/journal
```

**Human-Readable Breakdown:**
> "Hey shell, make `/var/log/journal/` if it doesn't exist. Confirm it was created. Then run `systemd-tmpfiles --create --prefix /var/log/journal` — that command consults the canonical tmpfiles rules in `/usr/lib/tmpfiles.d/systemd.conf` and applies the **correct ownership** (`root:systemd-journal`), **mode** (`2755`), and the **setgid bit** that ensures every file inside inherits the group. Finally list the directory again to prove the mode now ends in `2755` and inside it is still empty — journald will populate it after restart."

**Reading it left to right:**
- `mkdir -p /var/log/journal` → "create if missing; idempotent."
- `ls -ld /var/log/journal` → "directory metadata."
- `systemd-tmpfiles --create --prefix /var/log/journal` → "apply tmpfiles rules; sets owner, group, mode, SELinux context per `/usr/lib/tmpfiles.d/systemd.conf`."
- `ls -la /var/log/journal` → "full listing — should be empty `..` and `.` only on first run."

**The story:** Beginners create the directory and stop there. Then journald restarts and writes files into it with **the wrong group**, breaking access for users in `systemd-journal`. The `systemd-tmpfiles --create --prefix ...` step is the canonical fix — it consults the same rules systemd uses on first boot and ensures the directory is exactly right. RHEL 9 also requires SELinux context to be correct; tmpfiles handles that too. Skip tmpfiles and the lab works on the first try but breaks for the second user. Run tmpfiles every time you create journal directories by hand.

**Expected output:**

```
drwxr-xr-x. 2 root root 6 May 27 09:31 /var/log/journal
drwxr-sr-x+ 2 root systemd-journal 6 May 27 09:31 /var/log/journal
total 0
drwxr-sr-x+ 2 root systemd-journal   6 May 27 09:31 .
drwxr-xr-x. 8 root root            218 May 27 09:31 ..
```

**Switches**

| Token | Meaning |
|---|---|
| `mkdir -p` | Idempotent create |
| `systemd-tmpfiles --create` | Apply tmpfiles rules |
| `--prefix DIR` | Limit rules to a subtree |
| `ls -ld` | Directory metadata |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Mode shows `drwxr-xr-x` (no setgid) | Re-run `systemd-tmpfiles --create --prefix /var/log/journal` |
| SELinux context wrong | `sudo restorecon -Rv /var/log/journal` |
| `journalctl: error: cannot write` after restart | Group is `root` instead of `systemd-journal`; rerun tmpfiles |

---

### Task 4 — Edit `journald.conf` to set `Storage=persistent` and size caps

**Purpose:** Pin the behavior explicitly so it doesn't drift if someone later removes `/var/log/journal/`.

```bash
sudo sed -i \
  -e 's/^#\?Storage=.*/Storage=persistent/' \
  -e 's/^#\?SystemMaxUse=.*/SystemMaxUse=200M/' \
  -e 's/^#\?SystemKeepFree=.*/SystemKeepFree=500M/' \
  -e 's/^#\?SystemMaxFileSize=.*/SystemMaxFileSize=20M/' \
  /etc/systemd/journald.conf

grep -E '^(Storage|SystemMaxUse|SystemKeepFree|SystemMaxFileSize)=' /etc/systemd/journald.conf
sudo systemd-analyze cat-config systemd/journald.conf | head -20
```

**Human-Readable Breakdown:**
> "Hey sed, do four in-place edits at once: uncomment-and-set `Storage=persistent`, `SystemMaxUse=200M`, `SystemKeepFree=500M`, `SystemMaxFileSize=20M`. The pattern `^#\?Storage=.*` matches the line whether or not it starts with `#`, then replaces the entire line with the uncommented version. Grep for the result so I can see the four lines exactly. Finally, `systemd-analyze cat-config` shows the full merged configuration including any drop-ins under `/etc/systemd/journald.conf.d/`."

**Reading it left to right:**
- `sed -i` → "**i**n-place edit."
- `-e EXPR` → "express; multiple `-e` flags chain edits."
- `s/PATTERN/REPLACEMENT/` → "substitute first match per line."
- `^#\?Storage=` → "anchor at line start; optional `#`; literal `Storage=`."
- `.*` → "rest of the line."
- `systemd-analyze cat-config` → "print the effective merged config including drop-ins."

**The story:** sed's `^#\?` trick is the most common one-shot config edit on RHEL — it doesn't matter whether the line starts as `#Storage=auto` or `Storage=auto`, the substitution unifies them to your desired value. Setting four directives in one `sed` invocation is safer than four sequential edits because a partial failure leaves a known state. The values themselves are deliberate: 200 MB total is enough for a week of typical RHEL chatter; 500 MB free guarantees you don't fill `/var`; 20 MB per file means rotation happens roughly daily on a busy host, giving you natural time-based partitioning.

**Expected output:**

```
Storage=persistent
SystemMaxUse=200M
SystemKeepFree=500M
SystemMaxFileSize=20M
# /etc/systemd/journald.conf
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=200M
SystemKeepFree=500M
SystemMaxFileSize=20M
ForwardToSyslog=no
```

**Switches**

| Token | Meaning |
|---|---|
| `sed -i` | In-place |
| `-e` | Multiple expressions |
| `^#\?KEY=` | Match commented or uncommented |
| `systemd-analyze cat-config` | Effective merged config |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `sed: no input files` | Forgot path argument; add `/etc/systemd/journald.conf` |
| `Permission denied` | Use `sudo sed -i ...` |
| Line not changed | The `\?` may not work in your sed dialect; try `(#)\\?` or remove `\?` after manually uncommenting |
| Backup created with `.bak` suffix | You added `-i.bak`; that's fine and recommended in production |

---

### Task 5 — Restart `systemd-journald` and watch journals migrate to disk

**Purpose:** Apply the configuration and observe the journal files appear under `/var/log/journal/`.

```bash
sudo systemctl restart systemd-journald
sleep 2
sudo ls -la /var/log/journal/
MACHINE_ID=$(cat /etc/machine-id)
echo "machine-id: $MACHINE_ID"
sudo ls -la /var/log/journal/$MACHINE_ID/ | head -10
journalctl --disk-usage
```

**Human-Readable Breakdown:**
> "Hey systemd, restart `systemd-journald` so it re-reads `journald.conf`. Wait two seconds for it to come up and create files. List `/var/log/journal/` — you should now see a subdirectory named after `/etc/machine-id`. Print that machine-id so I know what to look for. List inside that subdirectory — you'll see `system.journal` (active) and possibly `system@HASH.journal~` (archived). Finally, `--disk-usage` should now report a number — not zero — because the journal is on disk."

**Reading it left to right:**
- `systemctl restart systemd-journald` → "stop and re-start the daemon."
- `sleep 2` → "give it a moment to open files."
- `MACHINE_ID=$(cat /etc/machine-id)` → "read the unique 32-character ID into a variable."
- `/var/log/journal/$MACHINE_ID/` → "per-host directory; this is how a multi-host journal collection stays organized."
- `journalctl --disk-usage` → "should now be non-zero."

**The story:** `/etc/machine-id` is generated once at first boot and never changes. journald uses it to namespace journal files, which matters when log files from multiple hosts are ever pooled together (e.g., copied to a central syslog server). The directory layout is `/var/log/journal/<32-char-machine-id>/system.journal`. The `system.journal` file is the active write target; older entries roll over into `system@<hash>.journal` archives. Restarting journald is **non-destructive** — entries already in `/run/log/journal/` are flushed to `/var/log/journal/` and the daemon picks up writing from there. You should see disk usage jump immediately.

**Expected output:**

```
total 4
drwxr-sr-x+ 3 root systemd-journal   60 May 27 09:33 .
drwxr-xr-x. 8 root root             218 May 27 09:33 ..
drwxr-sr-x+ 2 root systemd-journal 4096 May 27 09:33 9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70
machine-id: 9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70
total 24580
drwxr-sr-x+ 2 root systemd-journal     4096 May 27 09:33 .
drwxr-sr-x+ 3 root systemd-journal       60 May 27 09:33 ..
-rw-r-----+ 1 root systemd-journal 16777216 May 27 09:33 system.journal
-rw-r-----+ 1 root systemd-journal  8388608 May 27 09:33 user-1000.journal
Archived and active journals take up 24.0M in the file system.
```

**Switches**

| Token | Meaning |
|---|---|
| `systemctl restart UNIT` | Stop + start |
| `/etc/machine-id` | Unique per-host ID |
| `$VAR` | Shell variable expansion |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `system.journal` not created | Directory mode wrong; rerun Task 3 tmpfiles |
| `Failed to start systemd-journald.service` | `journalctl -xeu systemd-journald` for the parse error |
| `--disk-usage` still tiny | journald wrote files but they're empty; trigger some activity (`logger "test"`) |

---

### Task 6 — Verify with `journalctl --header` that the active file matches the config

**Purpose:** Look at journald's internal view — which file it's writing to, what the active limits are.

```bash
journalctl --header | head -30
journalctl --header | grep -E 'File path|Sequential|Owner UID|Compatible flags|State'
journalctl _SYSTEMD_UNIT=systemd-journald.service --since "5 minutes ago" --no-pager | tail -5
```

**Human-Readable Breakdown:**
> "Hey journalctl, dump the binary header of the active journal file — the metadata that tells me which file, which boot, what compression, what sequence numbers. Grep for the most useful lines. Then read journald's own journal entries from the last five minutes — its startup messages confirm it loaded the new config."

**Reading it left to right:**
- `--header` → "print binary file metadata."
- `head -30` → "first 30 lines (one journal file's header)."
- `grep -E 'File path|...'` → "filter to interesting fields."
- `_SYSTEMD_UNIT=systemd-journald.service` → "journald logging about itself."
- `--since "5 minutes ago"` → "recent — should include the restart."

**The story:** `journalctl --header` is the deep-debug command. It tells you exactly which file is active, what compression is in use, how many entries have been written, and whether the file is sealed (FSS — forward-secure sealing, an advanced feature). If `File path` shows `/run/log/journal/...`, you're still volatile — config didn't take. If it shows `/var/log/journal/...`, persistence is working. journald's own log entries about itself ("Time spent on flushing to /var is 12.3ms") confirm the storage tier in human-readable terms.

**Expected output:**

```
File path: /var/log/journal/9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70/system.journal
File ID: 4b8d2a1c7e5f9b3a6c8d1e2f4a5b6c7d
Machine ID: 9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70
Boot ID: e7a4b3c2d1f5a6b7c8d9e0f1a2b3c4d5
Sequential number ID: 4b8d2a1c7e5f9b3a6c8d1e2f4a5b6c7d
State: ONLINE
Compatible flags: SEALED
Incompatible flags: COMPRESSED-ZSTD KEYED-HASH
Header size: 256
Owner UID: 0
File path: /var/log/journal/9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70/system.journal
State: ONLINE
May 27 09:33:02 host1 systemd-journald[1230]: Time spent on flushing to /var/log/journal/9a2d... is 14.231ms
May 27 09:33:02 host1 systemd-journald[1230]: System Journal (/var/log/journal/9a2d...) is 16.0M, max 200.0M
```

**Switches**

| Token | Meaning |
|---|---|
| `--header` | Binary file metadata |
| `_SYSTEMD_UNIT=` | Field filter |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `File path: /run/log/journal/...` | Persistence not active — re-check Task 3/4/5 |
| `State: ARCHIVED` and no `ONLINE` file | Restart journald: `sudo systemctl restart systemd-journald` |
| `max 4.0G` instead of `200.0M` | `SystemMaxUse=` not applied; rerun Task 4 sed |

---

### Task 7 — Generate some entries and watch disk usage grow

**Purpose:** Prove the journal is now writing to disk by sending log records and watching size increase.

```bash
journalctl --disk-usage
for i in $(seq 1 200); do logger -t persistence-test "marker line $i payload"; done
sleep 1
journalctl --disk-usage
journalctl -t persistence-test --since "1 minute ago" --no-pager | wc -l
journalctl -t persistence-test --since "1 minute ago" --no-pager | tail -3
```

**Human-Readable Breakdown:**
> "Hey shell, first record the current journal size. Then in a loop send 200 lines through `logger` with a custom syslog tag `persistence-test`. Wait a second for journald to commit them. Re-record the size — it should be bigger. Then query the journal for just our test tag and count how many entries landed (should be 200), and peek at the last three so we know the format is right."

**Reading it left to right:**
- `logger -t TAG "message"` → "send a message to syslog/journal with a custom tag."
- `for i in $(seq 1 200); do ... done` → "loop 200 iterations; `seq 1 200` produces `1 2 3 ... 200`."
- `journalctl -t persistence-test` → "filter by syslog identifier (the `-t` value from `logger`)."
- `wc -l` → "count lines."

**The story:** `logger` is the universal "write to syslog" client; with `-t TAG` it tags entries so you can find them later. Generating 200 entries from a loop is the cheap way to prove (a) journald is receiving entries, (b) those entries are written to disk (size grows), and (c) `journalctl` can find them by the tag. In production you'd never do this; in a lab it's the cleanest possible "did persistence work" demonstration. Note the asymmetry between `_COMM=` (the command name) and `-t TAG` / `SYSLOG_IDENTIFIER=` — `-t` is what the application *claims* it is; `_COMM=` is what the kernel *saw* the executable as.

**Expected output:**

```
Archived and active journals take up 24.0M in the file system.
Archived and active journals take up 24.4M in the file system.
200
May 27 09:35:01 host1 persistence-test[2901]: marker line 198 payload
May 27 09:35:01 host1 persistence-test[2902]: marker line 199 payload
May 27 09:35:01 host1 persistence-test[2903]: marker line 200 payload
```

**Switches**

| Token | Meaning |
|---|---|
| `logger -t TAG MSG` | Send tagged syslog message |
| `seq A B` | Numeric sequence |
| `journalctl -t TAG` | Filter by syslog identifier |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| Disk usage didn't grow | journald might still be volatile; recheck `journalctl --header` |
| `logger: command not found` | `dnf install -y util-linux` |
| Count is less than 200 | Pager interfered; add `--no-pager` |

---

### Task 8 — Exercise the vacuum commands to free space on demand

**Purpose:** Practice the three `--vacuum-*` operations that manually trim the journal.

```bash
journalctl --disk-usage
sudo journalctl --vacuum-time=1d
journalctl --disk-usage
sudo journalctl --vacuum-size=20M
journalctl --disk-usage
sudo journalctl --vacuum-files=5
ls -1 /var/log/journal/$(cat /etc/machine-id)/ | wc -l
```

**Human-Readable Breakdown:**
> "Hey journalctl, run three vacuum operations one after another. First, drop everything older than 1 day. Then drop everything that pushes the journal over 20 MB total. Then keep at most 5 journal files. After each, recheck disk usage so I can see the size shrink. Finally count how many files remain in the per-host journal directory."

**Reading it left to right:**
- `--vacuum-time=1d` → "delete archived journals older than 1 day."
- `--vacuum-size=20M` → "delete oldest archives until total ≤ 20 MB."
- `--vacuum-files=5` → "keep at most 5 journal files; delete older ones."
- `1d`, `1w`, `1month`, `1year` → "all valid time suffixes."
- `20M`, `500M`, `2G` → "size suffixes."

**The story:** The three vacuum operations are the manual emergency brakes. In normal operation, journald enforces `SystemMaxUse=` automatically — old entries are pruned as new ones arrive. The `--vacuum-*` commands are for the day a runaway process filled `/var` and you need to free space *now*. Vacuum only ever removes **archived** (rotated) journal files — the currently-active `system.journal` stays. That's why you sometimes see disk usage *not* drop after a vacuum if all your entries are still in the active file. Force a rotation with `sudo systemctl kill --signal=SIGUSR2 systemd-journald` first if you need to vacuum the active log too.

**Expected output:**

```
Archived and active journals take up 24.4M in the file system.
Deleted archived journal /var/log/journal/9a2d.../system@00060c.journal (8.0M).
Vacuuming done, freed 8.0M of archived journals from /var/log/journal/9a2d....
Archived and active journals take up 16.4M in the file system.
Deleted archived journal /var/log/journal/9a2d.../system@00060d.journal (4.0M).
Vacuuming done, freed 4.0M of archived journals from /var/log/journal/9a2d....
Archived and active journals take up 12.4M in the file system.
Vacuuming done, freed 0B of archived journals from /var/log/journal/9a2d....
3
```

**Switches**

| Token | Meaning |
|---|---|
| `--vacuum-time=Nd` | Older than N days |
| `--vacuum-size=NM` | Until total ≤ N MB |
| `--vacuum-files=N` | Keep at most N files |
| `SIGUSR2 systemd-journald` | Force rotation |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Vacuuming done, freed 0B` | All entries in active file; rotate first |
| `Permission denied` | Vacuum needs root: `sudo` |
| Wrong size suffix | Use `K`, `M`, `G`; lowercase variants accepted |

---

### Task 9 — Validate the configuration end-to-end with `journalctl --verify`

**Purpose:** Confirm the persistent journal files are intact and the configuration is coherent.

```bash
sudo journalctl --verify 2>&1 | tail -10
journalctl --header | grep -E 'File path|State|max'
systemctl show systemd-journald | grep -E 'Storage|SystemMaxUse|SystemKeepFree'
journalctl --list-boots --no-pager
```

**Human-Readable Breakdown:**
> "Hey journalctl, walk every journal file on disk and verify the binary integrity — hashes, offsets, magic numbers. Then re-check the active file's header. Then ask systemd what effective values are loaded for the three big directives. Finally re-list boots; on a freshly-persistent journal we still only see boot `0`, but Task 10 will fix that with a reboot."

**Reading it left to right:**
- `journalctl --verify` → "walk every file in `/var/log/journal/`, check magic numbers and hash chains."
- `2>&1` → "merge stderr (which is where verify prints) into stdout."
- `| tail -10` → "last 10 lines of verification output."
- `systemctl show systemd-journald` → "live effective config."

**The story:** Journal corruption is rare but possible — kernel panics during a write can leave a file in an inconsistent state. `--verify` is the integrity check; healthy output ends with `PASS`. If you see `FAIL`, the file is salvageable for older entries but you may lose the most recent few seconds; remove the bad file and journald will start fresh. This is the equivalent of `fsck` for the journal store. Run it after any unclean shutdown or kernel-level event.

**Expected output:**

```
PASS: /var/log/journal/9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70/system.journal
PASS: /var/log/journal/9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70/user-1000.journal
File path: /var/log/journal/9a2d5e74bc1c4a8e8f3a1b2c4d5e6f70/system.journal
State: ONLINE
max 200.0M
Storage=persistent
SystemMaxUse=200M
SystemKeepFree=500M
 0 e7a4b3c2d1f5a6b7c8d9e0f1a2b3c4d5 Tue 2026-05-27 09:33:02 EDT—Tue 2026-05-27 09:38:11 EDT
```

**Switches**

| Token | Meaning |
|---|---|
| `--verify` | Integrity check |
| `systemctl show` | Effective config |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `FAIL: ...` lines | `sudo journalctl --verify` shows offsets; rm the bad file if non-current |
| `Storage=auto` despite edit | journald didn't restart cleanly; `sudo systemctl restart systemd-journald` |

---

### Task 10 — Capstone: prove persistence across a reboot, then clean up

**Task statement:** *"Reboot the host and confirm `journalctl -b -1` returns yesterday's entries. Then restore the system to its pre-lab state: revert `journald.conf`, remove `/var/log/journal/`, restart `systemd-journald`."*

```bash
echo "BEFORE REBOOT: $(date)" | sudo systemd-cat -t lab-marker
journalctl -t lab-marker --no-pager
echo "Ready to reboot. On a live lab VM, run:  sudo reboot"
echo "After reboot, return here and continue with the verification block."

journalctl --list-boots --no-pager
journalctl -b -1 -t lab-marker --no-pager 2>/dev/null || echo "(run after reboot)"
journalctl -b -1 -p warning -u sshd --since yesterday --no-pager 2>/dev/null | tail -5 || true

cat <<'YAML'
- name: Ensure journald persists across reboot
  ansible.builtin.copy:
    dest: /etc/systemd/journald.conf
    content: |
      [Journal]
      Storage=persistent
      SystemMaxUse=200M
      SystemKeepFree=500M
      SystemMaxFileSize=20M
    owner: root
    group: root
    mode: '0644'
  notify: Restart journald
- name: Ensure /var/log/journal exists
  ansible.builtin.file:
    path: /var/log/journal
    state: directory
    owner: root
    group: systemd-journal
    mode: '02755'
  notify: Restart journald
YAML

BACKUP=$(ls /etc/systemd/journald.conf.bak.* 2>/dev/null | tail -1)
if [ -n "$BACKUP" ]; then sudo cp "$BACKUP" /etc/systemd/journald.conf; echo "Restored from $BACKUP"; fi
sudo rm -rf /var/log/journal
sudo systemctl restart systemd-journald
journalctl --disk-usage
ls /var/log/journal 2>/dev/null || echo "/var/log/journal removed (back to volatile)"
sudo rm -f /etc/systemd/journald.conf.bak.*
```

**Human-Readable Breakdown:**
> "Hey systemd, drop a clearly-tagged marker line into the journal so I can find it across a reboot. Print it now to prove it landed. Tell the user to reboot the VM manually (the lab can't reboot itself). After reboot, the verification block runs `--list-boots` (which should now show **two** boots, `-1` and `0`) and queries `-b -1 -t lab-marker` to find the line we left before the reboot — proof that persistence worked. Then show an Ansible equivalent. Finally restore `journald.conf` from the timestamped backup, remove `/var/log/journal/`, restart journald, and verify the system is back to its volatile baseline."

**Reading it left to right:**

| Block | What it does |
|---|---|
| `systemd-cat -t lab-marker` | Pipe stdin to journal with a tag |
| `echo "(run after reboot)"` | Fallback when `-b -1` not yet meaningful |
| Reboot (manual) | The actual test |
| `journalctl --list-boots` | Should now show `-1` (pre-reboot) and `0` (current) |
| `journalctl -b -1 -t lab-marker` | The marker line from before the reboot |
| Ansible heredoc | Repeatable encoding of the entire config |
| `cp BACKUP journald.conf` | Restore from Task 2's backup |
| `rm -rf /var/log/journal` | Remove the persistent directory |
| `systemctl restart systemd-journald` | Pick up restored config |

**The story:** This is the **payoff**. Before the reboot, `--list-boots` showed only one entry; after, it shows two, and the marker line you wrote before the reboot is still queryable via `-b -1`. That single fact is the entire RHCSA objective ticked off. Cleanup mirrors setup in reverse — restore the config, delete the directory, restart the daemon — and the host is exactly as you found it. The Ansible stanza is the production-grade encoding of the manual work; a properly-set-up RHEL fleet ships with this baked in via a playbook rather than ad-hoc edits.

**Expected output (before reboot):**

```
May 27 09:39:11 host1 lab-marker[3120]: BEFORE REBOOT: Tue May 27 09:39:11 EDT 2026
Ready to reboot. On a live lab VM, run:  sudo reboot
```

**Expected output (after reboot + cleanup):**

```
-1 e7a4b3c2d1f5a6b7c8d9e0f1a2b3c4d5 Tue 2026-05-27 09:33:02 EDT—Tue 2026-05-27 09:42:18 EDT
 0 f5d8c2b3a9e7d6c5b4a3928170615e4d Tue 2026-05-27 09:43:55 EDT—Tue 2026-05-27 09:48:00 EDT
May 27 09:39:11 host1 lab-marker[3120]: BEFORE REBOOT: Tue May 27 09:39:11 EDT 2026
May 27 09:18:02 host1 sshd[2999]: Connection closed by 198.51.100.7 port 44120 [preauth]
Restored from /etc/systemd/journald.conf.bak.1748345400
Archived and active journals take up 16.0M in the file system.
/var/log/journal removed (back to volatile)
```

**Switches**

| Token | Meaning |
|---|---|
| `systemd-cat -t TAG` | Pipe stdin to journal with tag |
| `journalctl -b -1` | Previous boot |
| `rm -rf DIR` | Recursive force remove |
| `ansible.builtin.file state=directory mode='02755'` | Setgid directory via Ansible |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `--list-boots` still shows one boot after reboot | `/var/log/journal/` was removed before reboot — re-run Tasks 3–5 then reboot |
| Marker line missing from `-b -1` | Marker was written *after* the reboot; rerun |
| `cp: cannot stat .bak.*` | Task 2 backup missing; manually restore by setting `Storage=auto` |
| Want to keep persistence but undo size cap | Re-edit `SystemMaxUse=` to empty string or comment line back out |

---

## ✅ Lab Checklist (10 Tasks)

- [ ] 01 Inspect starting state: `/var/log/journal/` absent, volatile, single boot
- [ ] 02 Back up and read `/etc/systemd/journald.conf`
- [ ] 03 Create `/var/log/journal/` and apply tmpfiles rules
- [ ] 04 Set `Storage=persistent`, `SystemMaxUse=200M`, `SystemKeepFree=500M`, `SystemMaxFileSize=20M`
- [ ] 05 Restart `systemd-journald` and confirm files appear under `/var/log/journal/<machine-id>/`
- [ ] 06 Inspect `journalctl --header` to confirm path is `/var/log/journal/...`
- [ ] 07 Generate 200 tagged entries with `logger` and watch disk usage grow
- [ ] 08 Exercise `--vacuum-time`, `--vacuum-size`, `--vacuum-files`
- [ ] 09 Run `journalctl --verify` and confirm `PASS` on each file
- [ ] 10 Capstone: write marker, reboot, prove `journalctl -b -1` finds it, then full restore

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| Created `/var/log/journal/` but skipped tmpfiles | Group `root` instead of `systemd-journal`; users can't read | `sudo systemd-tmpfiles --create --prefix /var/log/journal` |
| Edited `journald.conf` but didn't restart | New config not active; `systemctl show` proves it | `sudo systemctl restart systemd-journald` |
| Set `Storage=volatile` thinking it means "save to RAM faster" | Persistence disabled regardless of directory | Use `Storage=persistent` or `Storage=auto` |
| Set `SystemMaxUse=200` (no suffix) | Interpreted as bytes — journal dies instantly | Use `200M`, `1G`, etc. |
| Ran `--vacuum-size=20M` and disk didn't shrink | Active file not vacuumed | `sudo systemctl kill --signal=SIGUSR2 systemd-journald` to rotate first |
| Forgot to back up before editing | No clean rollback path | Always `cp journald.conf journald.conf.bak.$(date +%s)` |
| Removed `/var/log/journal/` while journald running | Daemon may keep the inode open; weird errors | Restart journald after removing directory |
| `journalctl -b -1` empty on persistent system | Vacuum or `SystemMaxFiles=` aged out the previous boot | Increase `SystemMaxUse=` or `SystemMaxFiles=` |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- "Preserve system journals" is on the objective list. Memorize Tasks 3–5 as a single 4-command answer: `mkdir`, `systemd-tmpfiles --create`, edit `Storage=persistent`, `systemctl restart`.
- Be ready to demonstrate `journalctl -b -1` works after a reboot.

**RHCE candidate**
- Drop the Task 10 Ansible stanza into a `journald` role; pair with a handler that restarts `systemd-journald`. Idempotent and exam-grade.

**SRE / Platform**
- A volatile journal turns post-mortems into mysteries. Every base image for production hosts should ship with `Storage=persistent` and a sane `SystemMaxUse=`.

**DevOps**
- For ephemeral cloud workers that you *want* to lose logs on terminate, leave `Storage=volatile` and ship logs to a central collector. Persistence is a deliberate choice, not a default.

**AI / MLOps**
- Training jobs run for days. A reboot mid-run is rare but devastating to debug if you have no logs. Persistence + `SystemMaxUse=2G` on training hosts is standard hardening.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| Query Logs with journalctl | The query language this lab makes meaningful across reboots |
| Understand Log Routing with rsyslog | The "other" log store under `/var/log/messages` and friends |
| Configure Logrotate | Rotation for `rsyslog` files; journald handles its own rotation via `SystemMaxFileSize` |
| Tune Filesystem Mount Options | `/var` mount options affect journald write durability |
| Scheduling Jobs with systemd Timers | Timer firings are journaled — persistence preserves them |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
