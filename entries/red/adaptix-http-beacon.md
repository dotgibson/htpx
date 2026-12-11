---
id: adaptix-http-beacon
title: HTTP(S) beacon with a shaped profile (AdaptixC2 BeaconHTTP)
section: Command & Control
phase: Command & Control
attack:
  tactic: TA0011
  techniques: [T1071.001]
platform: [windows, network]
certs: [osep, crto]
source: MITRE ATT&CK T1071.001; AdaptixC2 BeaconHTTP listener + profile tradecraft
pair: http-c2-default-profile
---

AdaptixC2's default channel is an HTTP(S) beacon to a listener fronted by a redirector.
Out of the box it is identifiable: a fixed set of URIs, a default `User-Agent`, and
beacon metadata carried in a predictable header or cookie. The operator's job is to
*shape the profile* — rewrite the URIs, headers and UA to mimic the target's real web
traffic (a CDN, an analytics endpoint, an internal app) so a single request is
indistinguishable from background noise.

```sh
# AdaptixC2: a BeaconHTTP listener; a profile rewrites URIs/headers/UA to blend in.
listener BeaconHTTP  host={{lhost}}  port={{port}}  profile=cdn-analytics.json
# generate the agent against it; sleep + jitter hide the cadence (see https-beacon-sliver)
```

What shaping cannot erase is the server side: an *unprofiled* or lazily-profiled
listener still answers with the framework's default response shape, and even a good
profile leaves the destination itself — a young, uncategorized domain contacted by one
stable UA — for the defender to rare-stack. Blend the content; you can't blend the fact
that nobody else in the enterprise talks to that host. See the paired detection.
