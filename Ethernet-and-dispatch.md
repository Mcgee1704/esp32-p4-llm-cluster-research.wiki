# Ethernet and dispatch

Ethernet carried inference/control traffic in the physical studies. USB-C supplied each board from the computer. The proposed permanent USB chain and PoE arrangement were not the measured inference setup.

## Dependent layer RPC: controlling the initial penalty

The first six-layer experiment used layers 0–2 on the coordinator and 3–5 on the worker, sequentially for each position. With one input token, 24 new tokens and three runs per mode, solo median latency was 20.895 s and split latency 33.982 s. Outputs matched, but the split took 62.63% longer.

The controlled transport sequence then recorded:

| Firmware / transport | Split median | Reported overhead | Connections |
| --- | --- | --- | --- |
| 0.1.1 baseline | 33.985522 s | 13.082353 s | 30 |
| 0.1.2 TCP_NODELAY | 21.484968 s | 0.565262 s | 30 |
| 0.1.3 TCP_NODELAY + reuse | 21.092464 s | 0.186020 s | 1 |

The final solo comparison was 20.895380 s, leaving about 0.94% split overhead. Regular RPC messages carried 1,216 bytes per direction: a 64-byte header and 288 FP32 activations. The reviewed MSS was 1,440 bytes and the lwIP timer 250 ms.

The controls strongly support a Nagle/delayed-ACK interaction as the main initial penalty. No packet capture was made, so the explanation is not packet-level proof.

Source: [transport study and controls](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/RESEARCH_REPORT.md).

## Independent requests: host control and autonomous dispatch

On complete model replicas, host-controlled parallel requests gave a median paired factor of 1.969818 over serial execution. Firmware 0.2.0 then moved placement onto the master P4:

- Clients submit jobs to the dispatcher on port 8081.
- Two forwarding tasks feed the local inference owner and the configured worker over port 80.
- A mutex-protected FIFO assigns jobs without requiring the client to choose a node.
- Readiness and model-identity guards reject incompatible work.
- Peer configuration persists in NVS; jobs and results remain in RAM.

The dispatcher comparison recorded 38.985 s master-only versus 21.231 s for two lanes, with a paired factor of 1.8361 and 16 matching outputs. These are independent-request results, separate from later 4+8 sharded inference.

## Recorded queue policy

| Property | Implemented policy |
| --- | --- |
| Queue/result slots | 8 RAM slots |
| Result budget | 160 KiB per result |
| Prompt / requested output | Up to 1,024 prompt bytes / 128 tokens |
| Queued expiry | 180 seconds |
| Cancellation | Queued jobs only |
| Reclamation | Terminal records may be evicted |
| Ambiguous backend POST | No automatic retry |

A busy-worker fallback was exercised. Cable/power fault handling was not established by that test, and queued expiry was unit-tested rather than demonstrated through a real 180-second outage.

## Scope of automation

Automatic **job dispatch** exists. Automatic neighbour discovery, membership management, factory-board installation and a third dispatch lane do not. The lab API uses a shared key over HTTP without TLS; it is a local prototype.

Sources: [dispatcher results](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/RESEARCH_REPORT.md), [API and queue guide](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/REPRODUCIBILITY.md) and [unimplemented onboarding design](https://github.com/Mcgee1704/esp32-p4-llm-cluster-research/blob/8486dd00fda59c1c7e44fd6199d7bb029ed71c86/docs/PRIOR_WORK_AND_PLANS.md).
