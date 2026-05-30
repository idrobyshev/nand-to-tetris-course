# Boolean Logic

## Boolean Algebra

Boolean algebra manipulates two-state binary values typically represented as:

* `true / false`
* `1 / 0`
* `yes / no`
* `on / off`

---

## Basic Logic Gates

### NOT Gate

The single-input **NOT** gate (also called an **inverter**) converts its input from `0` to `1` and vice versa.

```txt
Chip name: Not
Inputs: in
Outputs: out

Function:
If in = 0 then out = 1
else out = 0
```

---

### AND Gate

The **AND** gate returns `1` only when both inputs are `1`.

```txt
Chip name: And
Inputs: a, b
Outputs: out

Function:
If a = 1 and b = 1 then out = 1
else out = 0
```

---

### OR Gate

The **OR** gate returns `1` when at least one input is `1`.

```txt
Chip name: Or
Inputs: a, b
Outputs: out

Function:
If a = 0 and b = 0 then out = 0
else out = 1
```

---

### XOR Gate

The **XOR** (*exclusive OR*) gate returns `1` when the two inputs have different values.

```txt
Chip name: Xor
Inputs: a, b
Outputs: out

Function:
If a != b then out = 1
else out = 0
```

---

## Multiplexor (Mux)

A **multiplexor** is a three-input gate that uses one input, called the **selection bit**, to choose between the other two inputs, called **data bits**.

In other words:

* when `sel = 0`, output `a`
* when `sel = 1`, output `b`

```txt
Chip name: Mux
Inputs: a, b, sel
Outputs: out

Function:
If sel = 0 then out = a
else out = b
```

![Multiplexor](./images/multiplexor.png)

---

## Demultiplexor (DMux)

A **demultiplexor** performs the opposite operation of a multiplexor.

It takes a single input and routes it to one of two outputs according to the selector bit.

```txt
Chip name: DMux
Inputs: in, sel
Outputs: a, b

Function:
If sel = 0 then { a = in, b = 0 }
else { a = 0, b = in }
```

![Demultiplexor](./images/demultiplexor.png)

---

# Multi-Bit Versions of Basic Gates

## Multi-Bit NOT

An `n`-bit NOT gate applies the NOT operation to every bit in the input bus.

```txt
Chip name: Not16
Inputs: in[16]
Outputs: out[16]

Function:
For i = 0..15:
    out[i] = Not(in[i])
```

---

## Multi-Bit AND

An `n`-bit AND gate applies the AND operation to corresponding bit pairs in two input buses.

```txt
Chip name: And16
Inputs: a[16], b[16]
Outputs: out[16]

Function:
For i = 0..15:
    out[i] = And(a[i], b[i])
```

---

## Multi-Bit OR

An `n`-bit OR gate applies the OR operation to corresponding bit pairs in two input buses.

```txt
Chip name: Or16
Inputs: a[16], b[16]
Outputs: out[16]

Function:
For i = 0..15:
    out[i] = Or(a[i], b[i])
```

---

## Multi-Bit Multiplexor

An `n`-bit multiplexor works like a regular multiplexor, except that its inputs and outputs are `n` bits wide.

The selector is still a single bit.

```txt
Chip name: Mux16
Inputs: a[16], b[16], sel
Outputs: out[16]

Function:
If sel = 0 then
    for i = 0..15:
        out[i] = a[i]
else
    for i = 0..15:
        out[i] = b[i]
```

# Multi-Way Versions of Basic Gates

## Multi-Way OR

An `n`-way OR gate outputs `1` when at least one of its `n` input bits is `1`, and `0` otherwise.

Below is the 8-way version of this gate:

```txt id="lpajdt"
Chip name: Or8Way
Inputs: in[8]
Outputs: out

Function:
out = Or(in[0], in[1], ..., in[7])
```

---

## Multi-Way / Multi-Bit Multiplexor

An `m`-way `n`-bit multiplexor selects one of `m` input buses, each `n` bits wide, and forwards it to a single `n`-bit output bus.

The selection is controlled by `k` selector bits, where:

```txt id="jlwmfh"
k = log2(m)
```

### Example: 4-Way 16-Bit Multiplexor

```txt id="jlwmfh"
Chip name: Mux4Way16
Inputs:
    a[16], b[16], c[16], d[16],
    sel[2]

Outputs:
    out[16]

Function:
If sel = 00 then out = a
else if sel = 01 then out = b
else if sel = 10 then out = c
else if sel = 11 then out = d

Comment:
All assignments are 16-bit wide.

For example:
    out = a
means:
    for i = 0..15:
        out[i] = a[i]
```

---

## Multi-Way / Multi-Bit Demultiplexor

An `m`-way `n`-bit demultiplexor routes a single `n`-bit input bus into one of `m` possible `n`-bit output buses.

The selection is specified by `k` control bits, where:

```
k = log2(m)
```

### Example: 8-Way Demultiplexor

```
Chip name: DMux8Way
Inputs:
    in,
    sel[3]

Outputs:
    a, b, c, d, e, f, g, h

Function:
If sel = 000 then
    { a = in, b = c = d = e = f = g = h = 0 }

else if sel = 001 then
    { b = in, a = c = d = e = f = g = h = 0 }

else if sel = 010 then
    ...

else if sel = 111 then
    { h = in, a = b = c = d = e = f = g = 0 }
```

# Project

Implement the following logic gates:

```
Not
And
Or
Xor
Mux
DMux
Not16
And16
Or16
Mux16
Or8Way
Mux4Way16
Mux8Way16
DMux4Way
DMux8Way
```

[Basic Gates](./project/basic/)
[Multi Bit Gates](./project/multi-bit/)
[Multi Way Gates](./project/multi-way/)
