# Day 4 – Intro to the CLI

```
Whole: get into a Cisco switch and change its config safely
  ↓
1. Connect
   ├─ 1.1 Console port + rollover (console) cable
   └─ 1.2 Terminal app (PuTTY): 9600 baud, 8 data bits, no parity, 1 stop bit, no flow control
  ↓
2. Move between 3 modes
   ├─ 2.1 Switch>          user EXEC (look only)
   ├─ 2.2 Switch#          privileged EXEC (enable)
   └─ 2.3 Switch(config)#  global config (configure terminal)
  ↓
3. Protect privileged mode with a password
   ├─ 3.1 enable password                (plain text)
   ├─ 3.2 service password-encryption    (type 7, weak)
   └─ 3.3 enable secret                  (hashed, type 5 MD5, use this)
  ↓
4. Save the config
   ├─ 4.1 running-config  (RAM, live, lost on reboot)
   └─ 4.2 startup-config  (NVRAM, loaded at boot)
  ↓
5. Fix mistakes and type faster
   ├─ 5.1 no <command> = undo
   └─ 5.2 ? = help, Tab = complete, short forms (en, conf t)
```

## Details
- In Packet Tracer I skip the cable: click the switch → CLI tab.
- `enable` → `Switch#`; `configure terminal` → `Switch(config)#`; `exit` = back one level; `end` (or Ctrl+Z) = straight back to `Switch#`.
- `hostname SW1` changes the prompt to `SW1(config)#`.
- If both `enable password` and `enable secret` are set, the secret wins.
- `service password-encryption` only hides passwords as type 7, which is easy to crack. `no service password-encryption` does NOT decrypt passwords that are already encrypted.
- Save: `write memory` (or `write`, or `copy running-config startup-config`).
- Check: `show running-config` / `show startup-config`.
- My lab (12/21): set `hostname SW1` and `enable secret`, saw them in `show running-config`, then `write memory`.