# **UNS Grammar & Syntax**

### *The Language of `.unse` Expressions*

The UNS Runtime Playground exposes a small, focused expression language for experimenting with the **Universal Number Set** runtime model.

In this language you work with three main kinds of values:

* **Scalars** – real or complex numbers
* **UValues** – complex-valued per-microstate arrays (functions over microstates)
* **UStates** – normalized state vectors (\psi) used for readout

This page describes the **actual syntax and helpers** supported by the runtime IDE.

---

## 1. Core Syntax & Keywords

### 1.1 Declarations

There are two declaration forms:

```unse
let name = expression
state name = expression
```

* `let` defines a **scalar** or **UValue** binding.
* `state` defines a **UState** binding (a normalized state vector).

Examples:

```unse
let alpha = const(0.75)
let signal = lift1(sin, const(0))

state psi = psi_uniform()
state windowed = D(48, psi)
```

### 1.2 Readout

Readout uses the pipe-style syntax:

```unse
read(f | psi)
let z = read(f | psi)
```

* `f` is a **UValue**.
* `psi` is a **UState**.
* Result is a **scalar** (complex in general).

You can either:

* call `read(...)` as a top-level expression, or
* assign its result to a `let` binding.

Examples (seen in the IDE):

```unse
let baseline = read(wave | psi)
let shiftedRead = read(wave | shifted)

read(guard | psi)
```

---

## 2. Comments & Whitespace

Single-line comments:

```unse
// This is a comment
let x = const(1.0) // comment after code is fine
```

* Only `//` is supported for comments.
* Whitespace and newlines are free-form (no semicolons required).

---

## 3. Value Kinds

### 3.1 Scalars

Plain numbers:

```unse
0
1
-2.5
3.14159
```

Complex literals:

```unse
1 + 2i
-0.5i
3 - 4i
```

Booleans:

```unse
true
false
```

### 3.2 UValues

A **UValue** is a per-microstate value (a vector over the current microstate capacity). Most operators act on UValues.

They can be created by:

* `const(z)` — fills all microstates with the same scalar
* `lift1(...)` / `lift2(...)` — applying scalar functions across microstates
* `collection(...)`, `uvalue_of({...})`, `assemble {...}`, `inject(...)` — collection helpers

Example:

```unse
let alpha = const(0.75)
let idx   = lift1(index, const(0))
let wave  = lift1(sin, idx)
```

### 3.3 UStates

A **UState** is a normalized state (\psi) representing how readout weights microstates.

Constructors/Helpers include:

* `psi_uniform()` / `uniform_state()` – uniform state
* `state(uvalue)` – normalize a UValue into a state
* `delta_state(i)` – spike at a single microstate
* `state_range(start, end)` – window over an index range
* `state_from_mask(mask)` – build a state from a UValue mask

Examples:

```unse
state psi = psi_uniform()
state focused = delta_state(32)
state band = state_range(0, 128)
state fromMask = state_from_mask(mask_range(0, 256))
```

---

## 4. Operators

### 4.1 Infix UValue Operators

The core infix operators are:

* `+u` – UValue addition
* `*u` – elementwise UValue multiplication
* `*s` – scalar scaling of a UValue

They obey typical precedence:

* `*u` and `*s` bind tighter than `+u`.

Examples (from the IDE examples):

```unse
let alpha = const(0.75)
let beta  = const(0.25)

let probe = alpha +u (beta *s 2)

let idx   = lift1(index, const(0))
let a = lift1(sin, idx)
let b = lift1(cos, idx)

let hypSquared = (a *u a) +u (b *u b)
```

### 4.2 Lifted Scalar Functions

UNS uses **lift functions** to apply scalar functions across microstates.

#### `lift1(op, uvalue)`

Unary lifted functions:

```unse
let f = lift1(sqrt, probe)
let idx = lift1(index, const(0))
let primes = lift1(isPrime, idx)
let windowMask = lift1(windowWeight_3_4, idx)
```

Supported `lift1` operators (as per the IDE):

* Core math: `sqrt`, `sin`, `cos`, `log`, `abs`, `conj`
* Scalar helpers:

  * `index` — microstate index as scalar
  * `isPrime` — 1 if integer input is prime, 0 otherwise
  * `windowWeight_CENTER_WIDTH` — e.g. `windowWeight_3_4`, `windowWeight_96_48`, etc.

#### `lift2(op, a, b)`

Binary lifted functions:

```unse
let guard = lift2(divide, probe +u const(0.1), signal)
let fracAB = frac(a, b)            // sugar for lift2(divide, a, b)
```

Supported `lift2` ops include: `divide`, `pow`, `blend`, `lt`, `gt`, `eq`, `ge`, `le`.

---

## 5. Collections & Sparse Construction

The runtime provides several collection helpers for building UValues:

### 5.1 `collection(...)`

Creates a UValue from ordered samples:

```unse
let zeros = collection(const(0))
let aFew  = collection(const(1), const(2), const(3))
```

### 5.2 `uvalue_of({index: expr})`

Creates a sparse UValue from index:value pairs:

```unse
let spikes = uvalue_of({
  0: 1.0,
  16: 0.5,
  32: 0.25
})
```

(Indices refer to microstate positions.)

### 5.3 `assemble { ... }`

A more concise syntax for sparse “diff” or structured signals:

```unse
let diff = assemble {
  0: 0.2,
  1: 0.1,
  2: -0.2,
  3: 0.1,
  4: 0.1
}
```

### 5.4 `inject(value, index, M?)`

Injects a spike into a new or existing structure:

```unse
let spike = inject(0.5, 32)
let combined = diff +u spike
```

* Optional `M` lets you override the total microstate capacity; usually omitted and inferred.

---

## 6. Masks & State/Support Tools

The IDE exposes mask helpers that return UValues or UStates:

* `mask_range(start, end)` – UValue mask over an index range
* `mask_threshold(f, threshold)` – mask where `f` exceeds threshold
* `mask_lt(f, g)`, `mask_gt(f, g)`, `mask_eq(f, g)` — comparison masks
* `state_from_mask(mask)` – turn a mask UValue into a UState

Example (from the “Prime distribution” example):

```unse
let idx    = lift1(index, const(0))
let primes = lift1(isPrime, idx)

state psi = psi_uniform()

let global = meanU(primes, psi)

let firstBand = mask_range(0, 128)
let firstBandDensity = meanU(primes *u firstBand, psi)

read(primes | psi)
```

---

## 7. Aggregates & Statistics

A variety of helpers fold UValues into scalars:

* `mean(f)` — mean using a uniform state
* `integrate(f, psi)` / `integralU(f, psi)` — readout-like integrals
* `meanU(f, psi?)` — mean relative to a state
* `sumU(f, psi?)` — weighted sum
* `variance(f, psi)` / `varianceU(f, psi?)`
* `stddevU(f, psi?)` / `stdU(f, psi?)`
* `densityU(f, psi?)`
* `smoothness(f)` — diagnostic for signal roughness

Examples (from IDE docs and examples):

```unse
let roughness = smoothness(signal)

let global = meanU(primes, psi)
let localDensity = meanU(primes *u mask_range(0, 128), psi)
```

---

## 8. D-Transform & Invariance

The D-transform works on states:

```unse
state psi = psi_uniform()
state shifted = D(48, psi)
```

You can then compare readouts:

```unse
let baseline    = read(wave | psi)
let shiftedRead = read(wave | shifted)
```

The IDE docs mention using `D(k, psi)` to explore **symmetry/invariance** via state shifts.

---

## 9. Convenience UValue Helpers

Some helpers act directly on UValues:

* `absU(f)`, `negU(f)`, `sqrtU(f)`, `normU(f)`
* `addU(a, b)`, `subU(a, b)`, `mulU(a, b)`, `divU(a, b)`, `powU(a, b)`
* `frac(a, b)` — convenience wrapper around `lift2(divide, a, b)`

Examples:

```unse
let hypSquared = (a *u a) +u (b *u b)
let hyp        = sqrtU(hypSquared)

let zeros    = collection(const(0))
let unstable = divU(const(1), zeros)   // may produce novel values
```

---

## 10. Diagnostics: print & plot

Two helpers feed into the **Diagnostics** panel:

```unse
printU(signal)
plotU(signal)
```

* `printU(f)` — textual dump of per-microstate values
* `plotU(f)` — renders a chart of magnitudes

Examples (from the IDE examples):

```unse
printU(signal)
plotU(signal)

printU(unstable)
plotU(combined)
```

---

## 11. Simplex Operator Toolkit (IDE-Only Panel)

The right-hand **Simplex Toolkit** panel exposes additional operators that act on **raw numeric vectors** (JSON arrays), not `.unse` code directly:

* `NORM`, `MIX`, `MERGE`, `SPLIT`
* `CANCEL`, `CANCEL_JOINT`
* `MASK`, `PROJECT`, `OVERLAP`
* `DOT`, `DIST_L1`

These are run interactively by entering arrays like:

```text
[0.2, 0.3, 0.5]
[[0.6, 0.4], [0.1, 0.9]]
[0, 2]
```

They are **part of the runtime math**, but **not** currently first-class functions in `.unse` source; instead they’re accessed via the GUI’s “Simplex Toolkit” panel.

---

## 12. Example Programs (from the IDE)

### 12.1 Sample Program (from the playground)

```unse
// Sample UNS program demonstrating const, +u, *s, lifts, windowed states, read
let alpha = const(0.75)
let beta = const(0.25)
let probe = alpha +u (beta *s 2)
let signal = lift1(sqrt, probe)
let idx = lift1(index, const(0))
let windowMask = lift1(windowWeight_3_4, idx)
state psi = windowMask
let guard = lift2(divide, probe +u const(0.1), signal)
read(guard | psi)
```

### 12.2 Triangle Hypotenuse Example

```unse
// Compute sqrt(a^2 + b^2) per microstate
let idx = lift1(index, const(0))
let a = lift1(sin, idx)
let b = lift1(cos, idx)
let hypSquared = (a *u a) +u (b *u b)
let hyp = sqrtU(hypSquared)
plotU(hyp)
```

### 12.3 Prime Distribution Example

```unse
// Compare global vs windowed prime densities
let idx = lift1(index, const(0))
let primes = lift1(isPrime, idx)
state psi = psi_uniform()
let global = meanU(primes, psi)
let firstBand = mask_range(0, 128)
let firstBandDensity = meanU(primes *u firstBand, psi)
read(primes | psi)
```

---

## 13. Reserved Keywords (Future Use)

The IDE marks these as **reserved** for future language features:

```text
novel
uvalue
ustate
scalar
fn
type
```

They should not be used as identifiers in `.unse` code.

---

## 14. Summary

The UNS `.unse` language is:

* **Expression-focused** – everything is built from `const`, `lift1`, `lift2`, and infix `+u`, `*u`, `*s`.
* **State-aware** – `state` bindings and `read(f | psi)` are first-class.
* **Collection-friendly** – `uvalue_of`, `collection`, `assemble`, `inject`, masks, and range helpers make it easy to build structured signals.
* **Analysis-ready** – aggregates (`meanU`, `varianceU`, etc.), `smoothness`, `printU`, and `plotU` turn the editor into a live lab.

