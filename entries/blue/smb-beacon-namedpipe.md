---
id: smb-beacon-namedpipe
title: Detect SMB-named-pipe C2 — pipe creation + peer-to-peer 445 (Sysmon 17/18)
detection: splunk-spl
event_ids: [17, 18]
attack:
  tactic: TA0011
  techniques: [T1090.001]
source: Sysmon EID 17/18 (pipe created/connected); SMB peer-to-peer beacon analysis
pair: adaptix-smb-beacon
---

An SMB-pipe beacon hides the one thing a direct beacon shows — an outbound session —
but it pays for it by **creating a named pipe** on the egress-less host, and Sysmon
records that: EID 17 when a process creates a pipe, EID 18 when one connects to it.
The default pipe names C2 frameworks ship are the highest-fidelity start (Cobalt
Strike's `msagent_*`, `MSSE-*`, the `status_*` family; AdaptixC2's configurable
default), but operators rename them, so do not stop at a name list.

The durable signal is *topology*: a pipe created or connected by a process that is not
a normal pipe server, on a workstation, paired with an SMB session between two
non-server hosts. Workstation-to-workstation 445 is rare in a real network; a named
pipe plus that peer link is the P2P beacon the egress hunt can't see.

```spl
index=sysmon (EventCode=17 OR EventCode=18)
| rex field=PipeName "^\\\\(?<pipe>[^\\\\]+)"
| search PipeName!="\\*"
| eval known_c2=if(match(PipeName,"(?i)msagent_|MSSE-|status_|postex_|mojo\.\d|\\\\adaptix"),1,0)
| stats count values(Image) as procs dc(Computer) as hosts by PipeName, known_c2
| where known_c2=1 OR count<5
| sort -known_c2, count
```

Baseline it: a handful of pipe names (browser IPC, RPC, `wkssvc`/`srvsvc`) dominate
and are safe to drop. Enrich EID 18 with the 445 peer so a rare pipe *and* a
workstation-to-workstation SMB session escalate together — that pair is what a renamed
beacon can't shed.
