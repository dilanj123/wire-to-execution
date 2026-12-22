# Wire to Execution

The next iteration of [Wire to Decision](https://github.com/dilanj123/wire-to-decision):
a 64-bit streaming market-data pipeline in SystemVerilog.

Ethernet II / IPv4 / UDP / MoldUDP64 / TotalView-ITCH parsing feeds a
pipelined order book and a simple threshold decision engine, with embedded
telemetry counters and a latency histogram. A Python oracle and a C++20
checker independently derive the same decisions from the same frames.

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
