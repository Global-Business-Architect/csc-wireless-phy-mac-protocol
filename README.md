# CSC Wireless PHY/MAC Cross-Layer Control Protocol (v2.0.0)

**Field-verified PHY/MAC cross-layer optimization & deterministic handover control engine for 5G SA, 6G, NTN (LEO Satellite), and Multi-Link Wireless Networks.**

[![L402 Enabled](https://img.shields.io/badge/Payment-L402%20Lightning-orange)](https://csc-wireless-gateway.independent-api-dev.workers.dev/.well-known/l402.json)
[![MCP Ready](https://img.shields.io/badge/Discovery-MCP%20%2F%20llms.txt%20%2F%20OpenAPI-blue)](https://csc-wireless-gateway.independent-api-dev.workers.dev/llms.txt)

## Background & Field Drive-Test Insights
Conventional wireless stacks suffer from severe throughput degradation and packet stalls ("pake-domari") due to state mismatches across protocol layers:
* **L1/L4 TCP Congestion Misjudgment:** Transient urban deep fades or glass reflections trigger L1 packet drops that L4 TCP misinterprets as network congestion, collapsing data rates.
* **Layer-3 (RRC) Handover Deadlocks:** Dropped RRC reconfiguration messages during cell transitions lock UE and base stations in mutual wait states.
* **Thermal Throttling & 5G/4G Ping-Pong:** Multi-link carrier aggregation (Sub6 + mmWave + LTE) induces modem thermal throttling and rapid 5G-to-4G fallback loops.
* **Terrestrial-to-NTN (Satellite) Latency Jumps:** High-latency propagation shifts during terrestrial-to-LEO satellite handovers break standard HARQ/RRC timers.

## Live Autonomous Edge Gateway (Direct HTTP / L402)
No centralized package manager installation is required. Autonomous agents and edge controllers can discover and invoke the control engine directly via HTTP:

* **Base Gateway URL:** `https://csc-wireless-gateway.independent-api-dev.workers.dev`
* **Agent Direct Spec (`llms.txt`):** `https://csc-wireless-gateway.independent-api-dev.workers.dev/llms.txt`
* **L402 Discovery Manifest:** `https://csc-wireless-gateway.independent-api-dev.workers.dev/.well-known/l402.json`
* **OpenAPI 3.1 Specification:** `https://csc-wireless-gateway.independent-api-dev.workers.dev/openapi.json`
* **Optimization Execution:** `POST https://csc-wireless-gateway.independent-api-dev.workers.dev/v1/optimize`

## Modular Control Tiers (Claims 1–31)
| Tier | Module | Target Capabilities | L402 Rate |
| :--- | :--- | :--- | :--- |
| **Tier 1** | `ENTRY_CROSS_LAYER_CORE` (Claims 1–10) | Preemptive L1/L4 ECN signaling (packet stall prevention) & single-band adaptive handover threshold | **21 sats** |
| **Tier 2** | `MULTILINK_AND_THERMAL_GUARD` (Claims 11–20) | Sub6/mmWave/LTE multi-link packet synthesis, thermal throttle mitigation & 5G/4G ping-pong suppression | **100 sats** |
| **Tier 3** | `NTN_AND_OPENRAN_PRO` (Claims 21–31) | Terrestrial-to-LEO satellite latency compensation & Open RAN Layer-3 RRC deadlock bypass | **500 sats** |

## Quick Start (cURL)
```bash
# 1. Request PHY/MAC control context (returns HTTP 402 with Macaroon & BOLT11 Invoice)
curl -i -X POST [https://csc-wireless-gateway.independent-api-dev.workers.dev/v1/optimize](https://csc-wireless-gateway.independent-api-dev.workers.dev/v1/optimize) \
  -H "Content-Type: application/json" \
  -d '{"tier": 1, "network_mode": "5G_SA", "rssi_dbm": -74.5, "max_latency_ms": 1.5}'

# 2. Settle Lightning invoice and retry with L402 credential
curl -X POST [https://csc-wireless-gateway.independent-api-dev.workers.dev/v1/optimize](https://csc-wireless-gateway.independent-api-dev.workers.dev/v1/optimize) \
  -H "Content-Type: application/json" \
  -H "Authorization: L402 <macaroon>:<preimage>" \
  -d '{"tier": 1, "network_mode": "5G_SA", "rssi_dbm": -74.5, "max_latency_ms": 1.5}'
