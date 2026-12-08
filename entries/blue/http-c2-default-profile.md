---
id: http-c2-default-profile
title: Detect HTTP C2 by default/unprofiled listener artifacts + rare destination (proxy)
detection: splunk-spl
event_ids: []
attack:
  tactic: TA0011
  techniques: [T1071.001]
source: Proxy/Zeek HTTP logs; default-profile fingerprinting + rare-destination stacking
pair: adaptix-http-beacon
---

Two arms, and the order matters. The fast, fragile arm is the **default profile**: a
listener an operator stood up without shaping answers with the framework's stock
fingerprint — a known `User-Agent`, a fixed URI set, beacon metadata in a specific
header or cookie. Those are high-fidelity while they last, and worthless the moment the
operator loads a profile — treat a default-artifact hit as a build-era IOC, not an
invariant, exactly as with a JA3 (see mtls-c2-ja3).

The durable arm is the **destination**: a shaped profile makes each request look
ordinary, but it cannot make the host popular. Rare-stack HTTP destinations per client,
enrich with domain age and category, and the beacon surfaces as a stable user-agent
talking to a young, uncategorized, low-population host — the thing shaping can't hide.

```spl
index=proxy
| eval default_ua=if(match(http_user_agent,"(?i)adaptix|AdaptixBeacon|^Mozilla/5\.0 \(Windows NT 10\.0; Trident"),1,0)
| stats count dc(src_ip) as clients values(uri_path) as uris by dest, http_user_agent, default_ua
| lookup domain_intel domain AS dest OUTPUT age_days, category
| where default_ua=1 OR (clients<=2 AND (age_days<90 OR category="uncategorized"))
| sort -default_ua, clients
```

Pair it with the inter-arrival analytic (https-beacon-jitter): cadence, default
artifacts and a rare destination are three independent tells, and an operator who
defeats one rarely defeats all three at once.
