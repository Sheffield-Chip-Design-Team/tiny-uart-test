# BSS UART bring-up plan

For the first board with a TTSKY26b chip on it. Every step says what to do, what to expect and what a failure means. Steps 1 to 6 need only the demo board and one jumper wire.

**Status:** waiting for silicon. The Python steps below pass in simulation against the RTL that was taped out (`ttsky26b-tapeout`); nothing here has run on a chip yet.

## What you need

- Tiny Tapeout demo board with a TTSKY26b chip, and a USB cable
- One female-to-female jumper wire
- Step 7 only: a USB to UART adapter set to **3.3 V** (the chip's inputs are not 5 V tolerant)
- Useful: a logic analyser on `uio[0]`, `uio[1]` and `uo[1:0]`

## Read this first

The handshake pins are made for logic running on the chip's clock, not for a person or a slow microcontroller:

- **`tx_valid` and `rx_valid` must be high for exactly one clock.** The FIFO flags update one clock late. Holding `tx_valid` queues the same byte again and again. Holding `rx_valid` reads past the end of the FIFO, and `rx_ready` then stays high until a reset.
- **Leave a few clocks between writes.** Four bytes written on four clocks in a row come out as three.
- **A received byte is on `uo` for two clocks only,** 31 ns at 64 MHz.

So the plan stops the clock, gives one clock pulse by hand, reads, and starts the clock again. The design is fully static, so stopping the clock loses nothing. For the same reason, do not use the demo board's DIP switches for the handshakes.

## Steps

### 1. Select the design

Plug in the board, confirm the factory test counts on the 7-segment display, then open the REPL (the [Commander app](https://commander.tinytapeout.com/) has one) and paste:

```python
from ttboard.mode import RPMode

tt.shuttle.tt_um_enjimneering_bss_uart.enable()    # project 811
tt.mode = RPMode.ASIC_RP_CONTROL                   # the RP2 drives the inputs
tt.clock_project_stop()

def clocks(n):
    for _ in range(n):
        tt.clock_project_once()

def setup(baud=7, parity=0, read=0):
    # uio[4:2] baud rate, uio[5] parity, uio[6] rx_valid
    tt.uio_in.value = baud << 2 | parity << 5 | read << 6

def reset():
    tt.ui_in.value = 0
    setup()
    tt.uio_oe_pico.value = 0b01111100              # never drive uio[0], [1] or [7]
    tt.reset_project(True)
    clocks(5)
    tt.reset_project(False)
    clocks(5)

reset()
print("status =", tt.uo_out.value)
assert int(tt.uo_out.value) == 0b00000001          # tx_ready high, rx_ready low
assert tt.uio_out.value[1] == 1                    # an idle serial line is high
```

**Expect** `status = 00000001`. **If not:** check the project number, then try `reset()` again. All zeros usually means the design is not selected.

### 2. One byte round the loop, clocked by hand

Fit the jumper from `uio[1]` (TX) to `uio[0]` (RX).

```python
def send(byte):
    tt.clock_project_stop()
    tt.ui_in.value = 0x80 | byte                   # tx_valid with the data
    tt.clock_project_once()                        # exactly one clock
    tt.ui_in.value = byte
    clocks(4)

def receive():
    tt.clock_project_stop()
    setup(baud, parity, read=1)
    tt.clock_project_once()                        # exactly one clock
    setup(baud, parity)
    byte = int(tt.uo_out.value)                    # on uo for two clocks
    clocks(4)
    return byte

baud, parity = 7, 0                                # 460800: 139 clocks a bit
send(0x55)
waited = 0
while not tt.uo_out.value[1] and waited < 3000:    # rx_ready
    clocks(1)
    waited += 1
got = receive()
print("sent 0x55, got", hex(got), "after", waited, "clocks")
assert got == 0x55
```

**Expect** `0x55` after about 1,310 clocks. **If it times out:** check the jumper, then run step 3 to see whether TX moves at all.

### 3. Look at the wire

Reads the TX pin in the middle of each bit, with parity on.

```python
reset()
baud, parity = 7, 1
setup(baud, parity)
send(0x55)
while tt.uio_out.value[1]:
    clocks(1)                                      # wait for the start bit
clocks(69)
frame = ""
for bit in range(11):
    frame += str(int(tt.uio_out.value[1]))
    clocks(139)
print("frame on the wire =", frame)
assert frame == "01010101001"                      # start, 8 data bits LSB first, even parity, stop
```

**Expect** `01010101001`. A frame that slips later in the byte points at the baud rate generator.

### 4. The FIFOs

Both FIFOs hold four bytes. Sends four before reading any.

```python
reset()
baud, parity = 7, 0
for c in b"SHaR":
    send(c)
clocks(6500)
text = ""
while tt.uo_out.value[1]:
    text += chr(receive())
print("received =", text)
assert text == "SHaR"
```

**Expect** `SHaR`. A missing or repeated letter means a FIFO pointer problem.

### 5. Full speed, every baud rate

The same loop with the real 64 MHz clock. The clock is stopped only for the two handshakes.

```python
import time

RATES = [1200, 2400, 4800, 9600, 19200, 38400, 57600, 460800]
for parity in (0, 1):
    for baud in range(8):
        reset()
        setup(baud, parity)
        send(0x2A)
        tt.clock_project_PWM(64000000)
        time.sleep_ms(1 + 12000 // RATES[baud])
        tt.clock_project_stop()
        assert tt.uo_out.value[1], "nothing received at %d" % RATES[baud]
        got = receive()
        print("rate =", RATES[baud], "parity =", parity, "got", hex(got))
        assert got == 0x2A
```

**Expect** sixteen lines ending in `0x2a`. **If only the fast rates fail:** lower the clock (try 32 MHz; the baud rates halve with it) and note where it starts working.

### 6. How fast will it go?

Repeat step 5 with the `clock_project_PWM` value set to 32, 48, 60, 64 and 66 MHz, and write down the highest that passes. Layout timing at 64 MHz closed with 6.5 ns to spare at the slow corner, so 64 MHz should pass. The demo board tops out at about 66.5 MHz.

### 7. Talk to a computer

Remove the jumper. Connect adapter TXD to `uio[0]`, adapter RXD to `uio[1]`, and GND to GND. Set the terminal to 9600 baud, 8 data bits, no parity, 1 stop bit, and use `reset()`, `baud, parity = 3, 0`, `setup(3)`.

- **Chip to computer:** `send(ord("S"))` then `tt.clock_project_PWM(64000000)`. An `S` appears in the terminal.
- **Computer to chip:** with the clock running, type one letter, then call `chr(receive())`.

The chip sends 7-bit characters (the top bit is always 0) and receives all 8 bits. With parity on, a byte with the wrong parity is dropped without any flag, and the stop bit is not checked.

## Results

Fill this in on the day, one row per board, and open a pull request.

| Date | Board and chip | Who | 1 | 2 | 3 | 4 | 5 | 6: highest clock | 7 | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | |
