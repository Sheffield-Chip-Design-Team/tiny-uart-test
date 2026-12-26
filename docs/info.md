## How it works

Byte-Sized Serial (BSS) is the UART that SHaRC reuses across its designs. This chip puts it alone on one tile, with its settings on pins, so that it can be measured on its own.

- **Baud rate generator.** A 32-bit accumulator makes four ticks per bit. It carries the remainder forward, so the average rate is accurate at every setting.
- **Transmitter and receiver.** 8 data bits, least significant first, 1 stop bit, and optional even parity. The receiver samples the line four times per bit.
- **FIFOs.** Four bytes each way, with a valid/ready handshake.

| `uio[4:2]` | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Baud at 64 MHz | 1200 | 2400 | 4800 | 9600 | 19200 | 38400 | 57600 | 460800 |

`ui[6:0]` is the character to send; the eighth bit is sent as 0. `uo` shows the status, `tx_ready` on bit 0 and `rx_ready` on bit 1, except for two clocks after a read, when it is the received byte.

**`tx_valid` and `rx_valid` must be high for exactly one clock.** Held longer, `tx_valid` sends the byte again, and `rx_valid` reads the FIFO past empty, after which only a reset clears `rx_ready`. Leave about ten clocks between writes. A byte with the wrong parity is dropped, and the stop bit is not checked.

## How to test

Because the handshakes last one clock, let the demo board's microcontroller drive the pins, and stop the clock while it does:

1. Connect `uio[1]` (TX) to `uio[0]` (RX). Set the baud rate to 7 and parity off. Reset. `uo` reads `00000001`.
2. Put `0x55` on `ui[6:0]`, raise `ui[7]`, give one clock, and lower `ui[7]`.
3. Clock until `uo[1]` goes high, about 1,310 clocks.
4. Raise `uio[6]`, give one clock, and lower it. `uo` now reads `0x55` for two clocks.

Then run the clock at 64 MHz between the handshakes to test every baud rate. The Python for each step is in the bring-up plan in the [project repository](https://github.com/Sheffield-Chip-Design-Team/tiny-uart-test/blob/main/docs/bringup.md).

## External hardware

None for the loopback test, apart from one jumper wire. To talk to a computer, use a 3.3 V USB to UART adapter: its TXD to `uio[0]`, its RXD to `uio[1]`, and ground.
