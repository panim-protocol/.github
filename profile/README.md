<div align="center">

# PANIM Protocol

**A human-powered distributed compute network for AI workloads.**

[![Site](https://img.shields.io/badge/panim.app-181818?style=flat-square)](https://panim.app)
[![Whitepaper](https://img.shields.io/badge/whitepaper-v1.3-22d35b?style=flat-square)](https://github.com/panim-protocol/whitepaper)
[![Protocol](https://img.shields.io/badge/protocol-v1.4-22d35b?style=flat-square)](https://github.com/panim-protocol/spec)
[![Pilot](https://img.shields.io/badge/pilot-live%20·%20India-22d35b?style=flat-square)](https://panim.app)

</div>

---

PANIM binds together a fleet of operator-hosted edge nodes (**X-HUBs**), a
stateless mesh router, and a regional scheduler under a single, public
wire protocol. Operators host AI nodes at home and earn weekly; businesses
get on-demand compute at roughly **one-tenth** the cost of hyperscalers for
batch and latency-tolerant workloads.

The protocol, the operator SDK, the reproducible benchmark suite and the
whitepaper text all live here, in the open. The serving plane —
rightly — does not.

---

## Repositories

| Repository | Purpose |
|---|---|
| [**spec**](https://github.com/panim-protocol/spec) | Wire format, RFC index, TLA+ model of the lease state machine. The normative reference for any implementation. |
| [**x-hub-sdk**](https://github.com/panim-protocol/x-hub-sdk) | Operator SDK in Rust. `panim-rpc` codec + `x-hub-runtime` embedded runtime. The same code runs on every X-HUB. |
| [**benchmarks**](https://github.com/panim-protocol/benchmarks) | Reproducible cost & latency benchmarks against AWS / GCP / Azure. Every figure on [panim.app](https://panim.app) comes from here. |
| [**whitepaper**](https://github.com/panim-protocol/whitepaper) | LaTeX source of the protocol whitepaper, v1.3. Errata via pull request. |

---

## At a glance

```
5 584    online X-HUBs                  India · Mumbai + Pune + NCR
2.42M    tasks served · last 7 days     +8.4% week over week
228 ms   median p99 latency             OCR batch · 224 × 224
13.8 W   sustained energy / node        fanless · 18 W peak
99.42%   30-day average uptime          across the live fleet
```

Public status board: [`status.panim.app`](https://panim.app).

---

## Roadmap (excerpt)

- **Jun 2026** · 5 500+ X-HUBs live · public benchmarks shipped · beta portal opens. **(now)**
- **Q3 2026** · EU mesh expansion · Frankfurt edge.
- **Q4 2026** · PANIM-RPC v2 · federated batching.
- **Q1 2027** · Mainnet · operator payouts open to public.
- **Q3 2027** · X-HUB Pro · 16 TOPS.

Full timeline: [panim.app#roadmap](https://panim.app/#roadmap).

---

## How to engage

- **Read** the [whitepaper](https://github.com/panim-protocol/whitepaper) — start with §1 (Protocol) and §3 (Security).
- **File an RFC** against [`spec`](https://github.com/panim-protocol/spec) if you want to change the protocol.
- **Open a PR** against [`x-hub-sdk`](https://github.com/panim-protocol/x-hub-sdk) for SDK-side bug fixes.
- **Reproduce a benchmark** with [`benchmarks`](https://github.com/panim-protocol/benchmarks).
- **Partner integrations** — `partners@panim.app`.
- **Security disclosures** — `security@panim.app`. See [RFC-0004](https://github.com/panim-protocol/spec/blob/main/rfcs/0004-security-model.md).

---

<div align="center">

PANIM AI SYSTEM LIMITED · Company No. 17269004 · Registered in England &amp; Wales
1 Church Avenue, Ampthill, Bedford, MK45 2PN · &copy; 2026

</div>
