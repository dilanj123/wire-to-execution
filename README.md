# Wire to Execution

The next iteration of [Wire to Decision](https://github.com/dilanj123/wire-to-decision):
a 64-bit streaming market-data pipeline in SystemVerilog.

Ethernet II / IPv4 / UDP / MoldUDP64 / TotalView-ITCH parsing feeds a
pipelined order book and a simple threshold decision engine, with embedded
telemetry counters and a latency histogram. A Python oracle and a C++20
checker independently derive the same decisions from the same frames.

## RTL diagram

Blue = datapath, orange = control, green = memory/state, purple = output, grey = external.

```mermaid
flowchart LR
    RX["64-bit RX stream"]:::ext --> ING["ingress FIFO"]:::mem
    ING --> PAR["parser_top<br/>Eth/IPv4/UDP/Mold"]:::data
    PAR --> DEC["wide ITCH decoder"]:::data
    DEC --> FIFO["event FIFO"]:::mem
    FIFO --> BOOK["pipelined order book"]:::mem
    BOOK --> ENG["decision engine"]:::out
    ENG --> OUT["BUY/SELL decision"]:::out
    PAR -. "fatal / recovery" .-> BOOK
    FIFO -. "taps" .-> TEL["telemetry<br/>counters + histogram"]:::ctrl
    BOOK -. "taps" .-> TEL
    ENG -. "taps" .-> TEL
    classDef data fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef ctrl fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef mem fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef out fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef ext fill:#f3f4f6,stroke:#6b7280,color:#111827
```

## Layout

- `rtl/w1/` — wide decoder, parser, event FIFO, pipelined book, telemetry, top
- `rtl/common/` — decision engine carried over from Wire to Decision
- `model/python/` — reference oracle and its tests
- `tb/` — cocotb tests for the decoder, parser, book, top and telemetry
- `tools/cpp/` — C++20 reference checker; `tools/host/` — host replay CLI
- `flow/w1_ecp5/` — ECP5 synthesis/route flow

## Status

Simulation and synthesis verified against the oracle, including a
100k-event stress run with no mismatches. ECP5 routed timing is
39.23 MHz against a 50 MHz constraint — not met yet, and no line-rate
or board claim is made.

AI-assisted development, like the original project.

## Running the tests

```bash
cd tb/w1_top && make SIM=verilator
```
