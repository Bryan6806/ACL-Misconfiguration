# ACL Misconfiguration Study (Cisco Packet Tracer)

Files for my research paper **"Measuring the Security and Availability Impact of ACL Misconfigurations: A Fault-Injection Study Using Cisco Packet Tracer"**.

Bryan Muhammad Fikar Soekotjo (76991), Vistula University, 2026

## What I did

I built a small network in Cisco Packet Tracer with Staff PCs, Guest PCs and two servers (Server-Web and Server-Finance). First I made a correct ACL (the baseline) and checked that it follows the access policy. Then I added one ACL mistake at a time (F1–F7) and ran the same 16 tests each time (ping and web from 4 PCs to 2 servers).

For every test I checked if the result matched the policy:
- **False permit (FP):** traffic that should be blocked got through (security problem)
- **False block (FB):** traffic that should be allowed was blocked (availability problem)

## Files

- `packet-tracer/` – 9 Packet Tracer files (baseline and F1–F7)
- `results_per_flow.csv` – raw results of every test (9 configs × 16 tests)
- `results_summary.csv` – totals per config
- `screenshots/` – evidence (optional)

Tested with Cisco Packet Tracer [VERSION].

## Access policy

| Who | Server-Web | Server-Finance |
|---|---|---|
| Staff | ping ✔, web ✔ | ping ✔, web ✔ |
| Guest | ping ✘, web ✔ | ping ✘, web ✘ |

## The mistakes I tested

| ID | Mistake |
|---|---|
| F1 | Broad "permit all Guest traffic" rule at the top |
| F2 | Broad "deny all Guest traffic" rule at the top |
| F3a | Overlapping rule in the right place (control) |
| F3b | Same overlapping rule in the wrong place |
| F4 | Redundant (extra, useless) rule |
| F5 | ACL on the wrong interface |
| F6 | ACL in the wrong direction (in instead of out) |
| F7 | Only deny rules, no permit rules (implicit deny) |

## Results

| Config | False permits | False blocks | Correct (of 16) |
|---|---|---|---|
| Baseline | 0 | 0 | 16 |
| F1 | 6 | 0 | 10 |
| F2 | 0 | 2 | 14 |
| F3a | 0 | 0 | 16 |
| F3b | 2 | 0 | 14 |
| F4 | 0 | 0 | 16 |
| F5 | 0 | 2 | 14 |
| F6 | 0 | 10 | 6 |
| F7 | 0 | 10 | 6 |

## How to check it yourself

1. Open a `.pkt` file in Packet Tracer.
2. On router R1, type `show access-lists` to see the ACL.
3. From each PC, ping `192.168.30.10` and `192.168.30.20`, and open both addresses in the Web Browser.
4. Compare the results with the policy table above.

## Notes

This is a small simulated network, so real networks may behave differently. Each setup was tested once because ACLs always give the same result. AI (Claude) helped me plan the experiment and write this README; I ran all the tests myself.
