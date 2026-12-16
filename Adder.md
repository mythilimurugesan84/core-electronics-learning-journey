

## 1. Introduction to Adders

An adder is a combinational logic circuit used to perform binary addition.

Adders are important components in:
- Computers
- Arithmetic Logic Units (ALUs)
- Microprocessors
- Digital calculators
- Embedded systems

There are two basic types of adders:

1. Half Adder
2. Full Adder

## 2. Half Adder

### Definition

A Half Adder is a combinational logic circuit that adds two single binary bits and produces two outputs: Sum and Carry.

### Inputs
- A
- B

### Outputs
- Sum
- Carry

### Boolean Expressions

**Sum:**

`Sum = A XOR B`

**Carry:**

`Carry = A AND B`

### Truth Table

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

### Half Adder Circuit

The circuit consists of two inputs A and B connected to:
- An XOR gate to generate Sum.
- An AND gate to generate Carry.

## 3. Full Adder

### Definition

A Full Adder is a combinational logic circuit that adds three binary bits and produces two outputs: Sum and Carry-out.

### Inputs
- A
- B
- Carry-in (Cin)

### Outputs
- Sum
- Carry-out (Cout)

### Boolean Expressions

**Sum:**

`Sum = A XOR B XOR Cin`

**Carry-out:**

`Cout = AB + ACin + BCin`

### Truth Table

| A | B | Cin | Sum | Cout |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |


### Full Adder Circuit

A Full Adder can be constructed using:
- Two Half Adders.
- One OR gate.

The first Half Adder adds A and B.

The second Half Adder adds the first Sum and Cin.

The OR gate combines the two carry outputs.

## 4. Difference Between Half Adder and Full Adder

| Half Adder | Full Adder |
|---|---|
| Has 2 inputs | Has 3 inputs |
| No carry-in | Has carry-in |
| Produces Sum and Carry | Produces Sum and Carry-out |
| Simpler circuit | More complex circuit |
| Cannot directly add an incoming carry | Can add an incoming carry |

## 5. Applications of Adders

1. Binary addition in computers.
2. Arithmetic Logic Units (ALUs).
3. Microprocessors and microcontrollers.
4. Digital calculators.
5. Address calculation in processors.
6. Digital signal processing systems.
 
