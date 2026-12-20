# Jacquard: a swatch

**A programmable loom for hardware protocols.** This repository is a swatch:
a small sample of the cloth, shown before the whole bolt. The full design
lives in a separate repository that is not published yet.

> *"The Analytical Engine weaves algebraical patterns just as the Jacquard loom
> weaves flowers and leaves."* (Ada Lovelace, 1843)

The Jacquard loom wove any pattern you could punch onto a card: same loom,
different cards, different cloth. Jacquard does the same for hardware
protocols. It is a small chip built around identical programmable engines
whose instruction set is designed for driving pins, sampling pins, counting
cycles and hitting timing exactly. UART, SPI, I2C and friends are not fixed
blocks of logic on the die. They are programs ("cards") loaded after the chip
is made. A new protocol is a new card, not new silicon.

Jacquard targets the IHP SG13CMOS5L 130 nm process through
[Tiny Tapeout](https://tinytapeout.com).

## What it can do

- **Talk to low-speed devices:** UART, SPI, I2C, 1-Wire, WS2812 LEDs, PS/2,
  JTAG, SWD, USB low-speed packets, CAN frames and 74HC595 shift registers.
  Each card is tested against an independently written model of the device.
- **Run protocols side by side:** every engine has its own program memory,
  FIFOs and pins, and runs independently with cycle-exact timing.
- **Convert protocols with no host:** a FIFO router feeds the bytes one
  engine receives straight into another engine's transmitter.
- **Sniff a bus:** an engine timestamps every edge like a logic analyzer;
  the host tool detects the baud rate and decodes the traffic.
- **Line coding in hardware:** CRC, bit stuffing, NRZI and differential
  output in each engine's shift path, the building blocks of USB and CAN.

![UART in, Jacquard, SPI out: gate-level simulation](images/converter-demo.svg)

*Protocol conversion with no host, simulated on the final gate-level netlist:
UART bytes enter one pin, one engine receives them, the FIFO router hands
each byte to a second engine, and it sends them out as SPI.*

## The chip

![Jacquard layout](images/layout-40mhz.png)

*The layout. The green blocks are the engines' SRAM program memories;
everything else is standard logic cells and their wiring.*

- The layout shown is signed off at 40 MHz in the worst corner (1.08 V, 125 °C)
- Clean on LVS, antenna and the Tiny Tapeout sign-off DRC
- Gate-level simulation of the final netlist passes

## How it is checked

- A cycle-accurate model of the chip is the executable specification.
- The RTL runs in lockstep with the model, compared on every engine register
  every cycle, with random programs and with every card.
- Formal proofs (k-induction) cover the FIFOs and the engine.
- Chip-level tests drive the real pins through the SPI host link, on the RTL
  and on the final gate-level netlist.

## The tools

Every tool is named after part of the weaving craft:

| Name | What it is |
|---|---|
| **warp** | the instruction set and register map, kept in one machine-readable file |
| **lisage** | assembler and disassembler for cards |
| **drawdown** | cycle-accurate model of the chip |
| **treadle** | host driver: load cards, configure engines, move data |
| **selvedge** | the verification suite |
| **pickglass** | sniffer decoding: waveforms, baud detection, VCD export |

## Status

The design is verified and its layout passes the Tiny Tapeout sign-off checks;
work on the final layout continues. More of the project will appear here over
time.
