
## 1. Introduction

A Multiplexer (MUX) is a combinational logic circuit that selects one input from multiple input signals and forwards the selected input to a single output.

It is also called a **Data Selector**.

A multiplexer uses select lines to decide which input should be connected to the output.

## 2. Basic Structure of a Multiplexer

A multiplexer consists of:

- Multiple data inputs
- Select lines
- One output

The number of select lines determines how many inputs can be selected.

Formula:

Number of inputs = 2^n

Where n is the number of select lines.

Examples:

| Select lines | Number of inputs |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |

## 3. 2:1 Multiplexer

A 2:1 MUX has:

- 2 data inputs: I₀ and I₁
- 1 select line: S
- 1 output: Y

### Selection Table

| S | Selected input | Output |
|---|---|---|
| 0 | I₀ | I₀ |
| 1 | I₁ | I₁ |

### Boolean Expression

Y = S' I₀ + S I₁

Explanation:

- When S = 0, input I₀ is selected.
- When S = 1, input I₁ is selected.

## 4. 4:1 Multiplexer

A 4:1 Multiplexer has:

- 4 data inputs: I₀, I₁, I₂, I₃
- 2 select lines: S₁ and S₀
- 1 output: Y

### Selection Table

| S₁ | S₀ | Selected input |
|---|---|---|
| 0 | 0 | I₀ |
| 0 | 1 | I₁ |
| 1 | 0 | I₂ |
| 1 | 1 | I₃ |

### Boolean Expression

Y = S₁'S₀'I₀ + S₁'S₀I₁ + S₁S₀'I₂ + S₁S₀I₃

### Example

Given:

- S₁ = 1
- S₀ = 0
- I₂ = 1

Since S₁S₀ = 10, input I₂ is selected.

Therefore:

Y = I₂ = 1

Important: The select lines choose the input, but do not change its value.

If all four data inputs are zero, the output will be zero regardless of the select-line combination.

## 5. Types of Multiplexers

Common multiplexer types include:

1. 2:1 Multiplexer
2. 4:1 Multiplexer
3. 8:1 Multiplexer
4. 16:1 Multiplexer

As the number of inputs increases, the number of select lines also increases.

## 6. Applications of Multiplexers

Multiplexers are used in:

1. Data selection and routing.
2. Communication systems.
3. Computer processors.
4. Digital signal processing.
5. Memory selection circuits.
6. Data transmission systems.
7. Digital control systems.

## 7. Advantages of Multiplexers

- Reduce the number of separate signal paths.
- Allow multiple inputs to share one output channel.
- Help simplify digital circuit design.
- Provide efficient data selection.

