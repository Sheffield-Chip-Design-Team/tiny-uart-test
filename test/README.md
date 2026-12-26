# Tests

[cocotb](https://docs.cocotb.org/en/stable/) tests, run with Icarus Verilog.

| Test | Checks |
|---|---|
| `test_rx` | A frame on the RX pin arrives as the right byte |
| `test_tx` | A byte is sent with the right start, data, parity and stop bits |

`vip/` holds the reusable UART model that both tests use.

```sh
pip install -r requirements.txt
make -B
```

The waveform is written to `tb.fst`. Open it with `gtkwave tb.fst tb.gtkw`, or with [Surfer](https://surfer-project.org).

To test the finished layout instead of the RTL, harden the project, copy its gate-level netlist here as `gate_level_netlist.v`, and run `make -B GATES=yes`. The `gds` workflow does this automatically.
