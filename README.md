<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/bss-uart-dark.svg">
    <img src="docs/logo/bss-uart-light.svg" width="521" alt="BSS UART">
  </picture>
</h1>

[![Tests](../../actions/workflows/test.yaml/badge.svg)](../../actions/workflows/test.yaml) [![Layout](../../actions/workflows/gds.yaml/badge.svg)](../../actions/workflows/gds.yaml) [![Datasheet](../../actions/workflows/docs.yaml/badge.svg)](../../actions/workflows/docs.yaml)

**A serial port you can drop into any chip, proven on its own first.** Byte-Sized Serial (BSS) is the UART that SHaRC reuses across its designs. This test chip puts it alone on a tile, with every setting on a pin, so that we can measure it before we depend on it.

<p align="center"><a href="#layout"><img src="docs/layout/all_layers.png" width="520" alt="The chip layout: coloured metal layers over rows of logic cells"></a></p>

**[Tiny Tapeout page](https://tinytapeout.com/chips/ttsky26b/tt_um_enjimneering_bss_uart)** · **[Datasheet](docs/info.md)** · **[Bring-up plan](docs/bringup.md)** · **[Manufactured version](../../releases/tag/ttsky26b-tapeout)** · **[SHaRC website](https://sheffield-chip-design-team.github.io/SHaRC/projects.html)**

## At a glance

| | |
|---|---|
| Made on | Tiny Tapeout SKY 26b, project 811, SkyWater 130 nm |
| Status | Being manufactured, chips expected early 2027 |
| Size | 1x1 tile, 161.00 × 111.52 µm |
| Logic | 1,249 standard cells, 186 of them flip-flops, joined by 38 mm of wire |
| Clock | 64 MHz, with 6.5 ns of each 15.6 ns cycle to spare at the slowest corner |
| Speeds | Eight, from 1,200 to 460,800 baud |
| Frame | 8 data bits, 1 stop bit, optional even parity |
| Buffers | 4 bytes each way |

## How it works

```mermaid
flowchart LR
  IN[ui: 7 data bits + tx_valid] --> TF[4-byte FIFO] --> TX[Transmitter] --> TXD[uio1: TX]
  SEL[uio4..2: baud select] --> NCO[32-bit fractional divider] -- 4 ticks a bit --> TX & RX
  RXD[uio0: RX] --> RX[Receiver] --> RF[4-byte FIFO] --> OUT[uo: status, or received byte]
```

**The baud rate generator** is a 32-bit accumulator, not a counter. Each clock adds a constant, and each overflow is a tick. A plain divider has to round to a whole number of clocks; this one carries the remainder forward, so its average rate is right to a tiny fraction of a percent at every speed.

**The receiver** looks at the line four times per bit. **Both directions** have a small FIFO with a valid/ready handshake, so the logic on the other side does not have to keep time with the wire.

| File | Does |
|---|---|
| [`src/bss_uart.v`](src/bss_uart.v) | The UART: this is the part to reuse |
| [`src/bss_uart_tx.v`](src/bss_uart_tx.v), [`src/bss_uart_rx.v`](src/bss_uart_rx.v) | Transmitter and receiver |
| [`src/bss_fifo.v`](src/bss_fifo.v) | The FIFO |
| [`src/bss_uart_params.vh`](src/bss_uart_params.vh) | Baud rate constants for a 64 MHz clock |
| [`src/tt_um_enjimneering_bss_uart.v`](src/tt_um_enjimneering_bss_uart.v) | Tiny Tapeout wrapper: connects the UART to the pins |

## Pins

| Pin | Direction | Function |
|---|---|---|
| `ui[6:0]` | in | Character to send (7 bits; the eighth is sent as 0) |
| `ui[7]` | in | `tx_valid`: queue the character. **One clock only** |
| `uo[7:0]` | out | Status: bit 0 `tx_ready`, bit 1 `rx_ready`. For two clocks after a read it is the received byte |
| `uio[0]` | in | RX |
| `uio[1]` | out | TX |
| `uio[4:2]` | in | Baud rate, below |
| `uio[5]` | in | Even parity on |
| `uio[6]` | in | `rx_valid`: read the next received byte. **One clock only** |
| `uio[7]` | out | `tx_ready` |

| `uio[4:2]` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Baud at 64 MHz | 1200 | 2400 | 4800 | 9600 | 19200 | 38400 | 57600 | 460800 |

The baud rate follows the clock: at 32 MHz, every rate halves.

## Known limits

Found while writing the bring-up plan, by simulating the taped-out RTL. They matter if you reuse the block.

- **The handshakes must last exactly one clock.** The FIFO full and empty flags update one clock late. Hold `tx_valid` and the byte is sent more than once. Hold `rx_valid` and the FIFO is read past empty, after which `rx_ready` stays high until a reset.
- **Leave a few clocks between writes.** Four writes on four clocks in a row send three bytes. Ten clocks apart, all four arrive.
- **No error flags.** A byte with the wrong parity is dropped silently, and the stop bit is not checked.

## Layout

The layout submitted to Tiny Tapeout ([`tinytapeout-sky-26b`](https://github.com/TinyTapeout/tinytapeout-sky-26b/tree/main/projects/tt_um_enjimneering_bss_uart), built from commit `059739e`), 161.00 × 111.52 µm (1x1 tile) in SKY130:

<p align="center"><img src="docs/layout/all_layers.png" width="640" alt="Full layout, all metal layers"></p>

Cells grey, Metal0 (local interconnect) teal, Metal1 light grey, Metal2 orange, Metal3 red, Metal4 purple, vias white.

| Cells and Metal0 | Metal1 | Metal2 |
|---|---|---|
| <img src="docs/layout/layer_cells_M0.png" width="260" alt="Cells and Metal0"> | <img src="docs/layout/layer_M1.png" width="260" alt="Metal1"> | <img src="docs/layout/layer_M2.png" width="260" alt="Metal2"> |
| **Metal3** | **Metal4** | **Vias** |
| <img src="docs/layout/layer_M3.png" width="260" alt="Metal3"> | <img src="docs/layout/layer_M4.png" width="260" alt="Metal4"> | <img src="docs/layout/vias.png" width="260" alt="Vias"> |

Metal4 is the top metal in this layout. Metal0 is the local interconnect layer. The vias image shows Via1 to Via3 together, each drawn up
to 0.11 µm wider per side, because a via is too small to see at this scale.

### Power network

VPWR red, VGND blue. The Metal4 straps run vertically and feed the Metal1 rails of the cell rows through via stacks.

<p align="center"><img src="docs/layout/power.png" width="640" alt="Power network"></p>

The images are made with [`docs/layout/render_layout.py`](docs/layout/render_layout.py) (KLayout), with the project's logo added in the corner afterwards.

## Run the tests

You need Python 3 and Icarus Verilog.

```sh
pip install -r test/requirements.txt
cd test
make -B
```

## Credits

James Ashie Kotey, Kreesha Ramachandran and Kwashie Andoh, SHaRC.

## Use it

Licensed under [Apache-2.0](LICENSE): free to use, change and build on, commercially too. Keep the licence and copyright notices, **credit SHaRC, and tell us what you made** on [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) or [Instagram](https://www.instagram.com/sharc_sheffield/). We would love to see it.

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)** (Sheffield Hardware and Reconfigurable Computing), the University of Sheffield's student-led chip design group. Made with [Tiny Tapeout](https://tinytapeout.com). · [Website](https://sheffield-chip-design-team.github.io/SHaRC/) · [LinkedIn](https://www.linkedin.com/company/sharc-sheffield/) · [Instagram](https://www.instagram.com/sharc_sheffield/)
