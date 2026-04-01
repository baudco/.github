# baudco

> contrarian concurrency for the masses

baudco is a loose collective of engineers building next-generation
**structured concurrency** and **computational trading** tooling on top
of Python's async ecosystem.  The work centers on the
[trio](https://trio.readthedocs.io) runtime and a commitment to radical
simplicity, end-to-end ownership, and zero corporate capture.

---

## Members

### goodboy

[@goodboy](https://github.com/goodboy) is the primary author of
[`tractor`](#tractor) and a founding collaborator on the
[`pikers`](https://github.com/pikers) trading org.  His public work
spans multi-processing runtimes, actor-model concurrency, real-time
financial data pipelines, and interactive developer tooling.

---

## Projects

### tractor

| | |
|---|---|
| **Repo** | [goodboy/tractor](https://github.com/goodboy/tractor) |
| **Language** | Python |
| **Status** | active — alpha/near-beta |
| **Stars** | 304 |
| **Topics** | structured-concurrency · actor-model · distributed-systems · multiprocessing · trio · rpc · streaming-data |

`tractor` is a **structured concurrency (SC) multi-processing runtime**
built on [trio](https://trio.readthedocs.io).  It treats every Python
process as a "trio-actor": an isolated, non-shared-memory worker running
its own `trio` event loop.  A hierarchy of *actor nurseries* forms a
distributed supervision tree in which any failure propagates up and
cancels the entire subtree — the same guarantee `trio` provides within a
single process, but now spanning multiple cores and multiple hosts.

**Key design points:**

- *End-to-end structured concurrency* — cancellation and error
  propagation are preserved across process and network boundaries via an
  SC-transitive IPC message spec.
- *Modular transport layer* — pluggable interchange formats (e.g.
  [msgspec](https://jcristharif.com/msgspec/)) and transport backends
  (TCP, RUDP, QUIC, WireGuard, Unix domain sockets, shared-memory ring
  buffers).
- *Native multi-host* — the same IPC/RPC surface works transparently
  over loopback or across a LAN/WAN without code changes.
- *Builtin debugger* — a multi-process-safe REPL via
  [pdbp](https://github.com/mdmintz/pdbp) with per-actor breakpoints.
- *"Infected asyncio" mode* — actors can host an `asyncio` event loop as
  a `trio` guest, enabling strict SC supervision of any `asyncio.Task`
  via the `tractor.to_asyncio` API.
- *`tractor.trionics`* — higher-level concurrency utilities: task
  fan-out broadcasting, multi-consumer async-context-manager caching, and
  a one-cancels-one `TaskMngr` supervisor (WIP).

`tractor` is the concurrency backbone of [`piker`](#piker).

---

### piker

| | |
|---|---|
| **Repo** | [pikers/piker](https://github.com/pikers/piker) |
| **Language** | Python |
| **Status** | active — pre-alpha / heavy development |
| **Stars** | 112 |
| **License** | AGPL-3.0 |
| **Topics** | algorithmic-trading · quantitative-trading · trading-platform · concurrency · real-time-processing · computational · finance · signal-processing |

`piker` is a **broker-agnostic, FOSS computational trading platform**
targeted at power Linux users and "hackers" who want full control of their
stack.  It is built from the ground
up on `tractor` and `trio` structured concurrency, meaning every
sub-system — data feeds, order routing, charting — lives in its own
supervised actor and can be run distributed across cores or hosts.

**Philosophy:**

- *100 % federated* — your code, your hardware, your data feeds, your
  broker fills; zero cloud dependency.
- *Zero web UI* — low-latency, native software using Qt and pyqtgraph for
  real-time OHLC charting and order-book visualization.
- *Maximal privacy* — broker and market-maker order-flow opacity by
  design; dark-volume support.
- *First-class parallelism* — streaming, tick processing, and order
  management are all concurrent, actor-based pipelines.
- *No suits* — licensed AGPL; explicitly not designed for corporate
  adoption.

**Live data / broker support:**

| Provider | Protocol |
|---|---|
| Interactive Brokers | `ib_insync` TWS API |
| Binance | Public WebSocket API |
| Kraken | Public WebSocket API |
| Questrade | REST (L1) |

The platform exposes an order mode (buy/sell staging via keyboard
shortcuts), a fuzzy symbol search across all loaded backends, and a
`pikerd` daemon that keeps data-feed actors alive between chart sessions
for near-instant re-connect.

---

### anyio-marketstore

| | |
|---|---|
| **Repo** | [pikers/anyio-marketstore](https://github.com/pikers/anyio-marketstore) |
| **Language** | Python |
| **Status** | active — early stage |
| **Stars** | 1 |

`anyio-marketstore` is an **async client/driver for
[marketstore](https://github.com/alpacahq/marketstore)**, the
time-series database purpose-built for financial tick and OHLCV data.
Built on [anyio](https://anyio.readthedocs.io), it integrates natively
with both `trio` and `asyncio` runtimes.

`piker` uses this library to persist and replay real-time feed data
without leaving the structured-concurrency task tree.

---

### pytest-dockerctl

| | |
|---|---|
| **Repo** | [pikers/pytest-dockerctl](https://github.com/pikers/pytest-dockerctl) |
| **Language** | Python |
| **Status** | stable utility |
| **Stars** | 2 |
| **License** | MIT |

`pytest-dockerctl` is a **pytest plugin** that provides a `dockerctl`
fixture backed by the [docker-py](https://github.com/docker/docker-py)
API.  It handles spinning up, configuring, and tearing down Docker
containers as part of a test session, making integration and system tests
against containerized services (e.g. `marketstore`, broker gateways)
straightforward to author.

```python
@pytest.fixture
def server_addrs(dockerctl):
    with dockerctl.run(
        'docker_repo/my_image',
        volumes={'/local/config': {'bind': '/etc/server/config'}},
        num=4,
    ) as containers:
        yield [c.attrs['NetworkSettings']['IPAddress'] for c in containers]
```

---
