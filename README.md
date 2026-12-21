# TTL Binary Adders

A collection of digital logic projects implementing binary adders using TTL integrated circuits and basic logic gates. The repository documents the development and simulation of 1-bit, 2-bit, and 4-bit binary adders, including their logic circuits and visual output.

## Projects

### 1-Bit Adder

A 1-bit binary adder implemented using XOR and AND logic gates, responsible for generating the Sum and Carry outputs.

**Circuit:**

![1-bit adder circuit](images/1_bit.jpg)

**Simulation:**

![1-bit adder simulation](images/1_bit.gif)

---

### 2-Bit Adder

A 2-bit binary adder built by combining logic gates to perform binary addition across two-bit inputs, handling both Sum and Carry operations.

**Circuit:**

![2-bit adder circuit](images/2_bit.jpg)

**Simulation:**

![2-bit adder simulation](images/2_bit.gif)

---

### 4-Bit Adder

A 4-bit binary adder designed using multiple TTL logic integrated circuits. The project includes the addition logic and a separate display stage responsible for presenting the resulting values on seven-segment displays.

**Addition circuit:**

![4-bit adder circuit](images/4_bit_sum.jpg)

**Display circuit:**

![4-bit adder display circuit](images/4_bit_disp.jpg)

**Simulation:**

![4-bit adder simulation](images/4_bit.gif)

---

## Technologies and Components

The projects use digital logic components from the TTL 74LS family, including:

| Integrated Circuit | Function |
|---|---|
| 74LS08 | Quad 2-input AND gates |
| 74LS86 | Quad 2-input XOR gates |
| 74LS32 | Quad 2-input OR gates |
| 74LS04 | Hex inverter |
| 74LS11 | Triple 3-input AND gates |
| 74LS47 | BCD-to-seven-segment decoder/driver |

## Repository Structure

```text
ttl-binary-adders/
├── README.md
├── images/
│   ├── 1_bit.webp
│   ├── 2_bit.webp
│   ├── 4_bit_sum.webp
│   └── 4_bit_disp.webp
└── gifs/
    ├── 1_bit.gif
    ├── 2_bit.gif
    └── 4_bit.gif
```

## About

These projects were developed as practical exercises in digital electronics, exploring binary arithmetic, combinational logic, and the implementation of arithmetic circuits using TTL integrated circuits.

All circuits were assembled and simulated in a digital circuit simulator.
