

## 1. Introduction to Logic Gates

Logic gates are the basic building blocks of digital electronics.

They perform logical operations on one or more binary inputs and produce a single binary output.

- 0 represents LOW or OFF.
- 1 represents HIGH or ON.

Logic gates are used in:
- Computers and processors
- Digital circuits
- Microcontrollers
- Memory devices
- Communication systems

## 2. AND Gate

**Definition:** The AND gate produces output 1 only when all its inputs are 1.

Boolean expression:

`Y = A · B`

Truth table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Example: A system operates only when both switches are ON.

## 3. OR Gate

**Definition:** The OR gate produces output 1 when at least one input is 1.

Boolean expression:

`Y = A + B`

Truth table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

Example: An alarm activates when either of two sensors detects something.

## 4. NOT Gate

**Definition:** The NOT gate reverses the input signal. It is also called an inverter.

Boolean expression:

`Y = A'`

Truth table:

| A | Y |
|---|---|
| 0 | 1 |
| 1 | 0 |

Example: If the input is HIGH, the output becomes LOW.

## 5. NAND Gate

**Definition:** NAND means NOT-AND. It produces the opposite output of an AND gate.

Boolean expression:

`Y = (A · B)'`

Truth table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Important: NAND is a universal gate.

## 6. NOR Gate

**Definition:** NOR means NOT-OR. It produces the opposite output of an OR gate.

Boolean expression:

`Y = (A + B)'`

Truth table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

Important: NOR is also a universal gate.

## 7. XOR Gate

**Definition:** XOR means Exclusive-OR. It produces output 1 when its inputs are different.

Boolean expression:

`Y = A ⊕ B`

Truth table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Example: XOR is used in binary addition and digital arithmetic circuits.

## 8. XNOR Gate

**Definition:** XNOR is the opposite of XOR. It produces output 1 when both inputs are the same.

Boolean expression:

`Y = (A ⊕ B)'`

Truth table:

| A | B | Y |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## 9. Comparison of Logic Gates

| Gate | Output is 1 when |
|---|---|
| AND | Both inputs are 1 |
| OR | At least one input is 1 |
| NOT | Input is 0 |
| NAND | Both inputs are not simultaneously 1 |
| NOR | Both inputs are 0 |
| XOR | Inputs are different |
| XNOR | Inputs are the same |

## 10. Universal Gates

NAND and NOR are called universal gates because any basic logic gate can be constructed using only NAND gates or only NOR gates.

This is important in digital circuit design because complex circuits can be implemented using a single type of universal gate.

## 11. Applications of Logic Gates

1. AND gates – Enable and control circuits.
2. OR gates – Alarm and switching circuits.
3. NOT gates – Signal inversion.
4. NAND gates – Digital circuit implementation.
5. NOR gates – Control and logic circuits.
6. XOR gates – Adders and parity generators.
7. XNOR gates – Equality comparators.

