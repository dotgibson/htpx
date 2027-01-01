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

AdaptixC2's stock artifacts are specific, so match them rather than a guessed string: the
default `User-Agent` is `Mozilla/5.0 (Windows NT 6.2; rv:20.0) Gecko/20121202 Firefox/20.0`,
the beacon id rides an `X-Beacon-Id` header, and the BeaconHTTP listener's stock URIs are
`POST`s to `/api/v1/status`, `/updates/check.php` or `/content.html`. Separately, the
**teamserver's** own 404 error page answers with `Server: AdaptixC2` (and `Adaptix-Version:
v1.2`) — a tell for the team-server endpoint, not for the beacon listener, so it rarely shows
in beacon traffic. Any one of these is the build-era tell.

```spl
index=proxy
| eval http_user_agent=coalesce(http_user_agent,"-")
| eval default_ua=if(match(http_user_agent,"(?i)^Mozilla/5\.0 \(Windows NT 6\.2; rv:20\.0\) Gecko/20121202 Firefox/20\.0$"),1,0)
| eval default_artifact=if(default_ua=1
      OR (http_method="POST" AND match(uri_path,"(?i)^/(api/v1/status|updates/check\.php|content\.html)$"))
      OR like(http_header,"%X-Beacon-Id%")
      OR like(server,"%AdaptixC2%"),1,0)
| stats count dc(src_ip) as clients values(uri_path) as uris by dest, http_user_agent, default_artifact
| lookup domain_intel domain AS dest OUTPUT age_days, category
| where default_artifact=1 OR (clients<=2 AND (age_days<90 OR category="uncategorized"))
| sort -default_artifact, clients
```

Pair it with the inter-arrival analytic (https-beacon-jitter): cadence, default
artifacts and a rare destination are three independent tells, and an operator who
defeats one rarely defeats all three at once.
