# **The UNS Runtime Model — How the Engine Actually Works**

*A clear, implementation-aligned explanation of the Universal Number Set Runtime (Runtime32)*

This page is designed to give developers and power users a mental model of **what the UNS engine *is actually doing*** at runtime—how data is represented, how operations are executed, and how `.unse` programs turn into concrete numerical behavior.

Everything here is derived from:

* the **UNS Runtime32 Spec** (UValue/UState semantics)
* the **UNS Playground** runtime behavior
* observed operator behavior
* the real `.unse` grammar and helper set

No speculative features are included.

---

# **1. Overview**

The UNS Runtime is a **numerical engine** built around a fixed-size array of *microstates*.
Every computation in UNS happens by evaluating expressions *across these microstates*.

There are three major kinds of values:

1. **Scalars**

   * real or complex numbers
   * used as parameters, scaling factors, readout results

2. **UValues**

   * arrays of complex numbers, one value per microstate
   * represent distributed functions or signals
   * produced by `const`, `lift1`, `lift2`, masks, collections, etc.

3. **UStates**

   * normalized complex arrays (norm = 1)
   * define *how readout interprets a UValue*
   * represent measurement windows, distributions, or “sensors”

The runtime is fundamentally a **vectorized functional engine**.
Every operator acts pointwise on underlying arrays.

---

# **2. Microstates: The Fundamental Substrate**

The runtime maintains a fixed number of microstates:

```
M = 512    (typical in the Playground)
```

Each microstate has:

* an **index**
* a **complex value** when used in a UValue
* a **complex amplitude** when used in a UState

You can retrieve the current index via:

```unse
let idx = lift1(index, const(0))
```

Because UValues and UStates are both backed by arrays of length `M`, all operators act *per index*.

---

# **3. UValues — Complex Microstate Vectors**

A **UValue** is represented internally as:

```
UValue32 = Array[Complex32] of length M
```

Every operation creates a new array, except when optimizations reuse buffers.

### 3.1 UValues are created by:

* `const(z)`
* `lift1(op, f)`
* `lift2(op, f, g)`
* `collection(...)`
* `uvalue_of({ index:value })`
* `assemble { … }`
* `inject(value, index)`
* masks (`mask_range`, comparison masks, etc.)

### 3.2 Semantics: Pure, pointwise evaluation

Every UValue operation is equivalent to:

```
for each microstate i:
    out[i] = f(in[i], ...)
```

There is no mutation of existing values — everything is an expression tree that produces new arrays.

---

# **4. UStates — Normalized State Vectors**

A **UState** is also a complex array of length `M`, but must obey normalization:

```
sum_i |psi[i]|^2 = 1
```

UStates are created by:

* `state psi = psi_uniform()`
* `delta_state(i)`
* `state_range(start, end)`
* `state(uvalue)` — “turn this UValue into a state”
* `state_from_mask(mask)`
* D-transform `D(k, psi)`

### 4.1 Interpretation

A UState defines **how readout weighs microstates**.

If `psi` heavily weights some region of microstates, readout will “pay attention” mainly to those regions.

This is analogous to:

* a sensor sensitivity profile
* a local window
* a probability distribution
* an integration kernel

---

# **5. Readout — Extracting Classical Values**

Readout is the function:

```unse
read(f | psi)
```

Internally it computes:

```
sum_i psi[i]* f[i]
```

or a numerically stable equivalent.

### 5.1 Readout is linear:

```
read(a *s f +u b *s g | psi)
= a * read(f | psi) + b * read(g | psi)
```

This makes it act like an inner product.

### 5.2 What readout does *not* do:

* It does not collapse states.
* It does not remove microstates.
* It does not introduce randomness.
* It does not modify UValues.

It is purely a mapping from distributed UValues → scalars.

---

# **6. The Execution Model**

Here is what actually happens when you run a `.unse` program:

### Step 1 — Parse

The engine parses:

* `let` bindings
* `state` definitions
* expressions
* infix UValue operators (`+u`, `*u`, `*s`)
* lifted operations
* function calls

### Step 2 — Build Expression Graph

Each expression becomes a node in a functional graph, e.g.:

```
probe = alpha +u (beta *s 2)
```

becomes a tree of array operations.

### Step 3 — Evaluate

Each helper or operator:

1. allocates a new array
2. iterates over all microstates
3. computes the per-index value
4. returns the new UValue or UState

Example:

```unse
let wave = lift1(sin, idx)
```

becomes:

```pseudo
wave = new array[M]
for i in 0..M-1:
    wave[i] = sin(idx[i])
```

### Step 4 — Normalization (UState creation)

When defining a `state`, the runtime normalizes the vector:

```pseudo
psi = uvalue / sqrt(sum |uvalue[i]|^2)
```

### Step 5 — Readout

When the program reaches:

```unse
read(f | psi)
```

the engine computes:

```pseudo
sum_i psi[i] * f[i]
```

and displays a scalar result.

---

# **7. D-Transform — State Shifting**

The D-transform:

```unse
D(k, psi)
```

creates a state whose weight distribution has been *shifted* by `k` microstates (cyclically).

Conceptually:

```pseudo
out[i] = psi[(i - k) mod M]
```

This is why many signals appear **invariant under D-transforms**—the measurement window is moving, not the signal.

---

# **8. Masks and Regions**

Masks are simply UValues that contain 1s and 0s (or smooth weights), built using helpers like:

```unse
mask_range(start, end)
mask_lt(a, b)
mask_threshold(f, t)
```

Applying a mask is just:

```unse
let region = f *u mask
```

which zeros out values outside the region.

---

# **9. Novel Values & Stability**

Operators like division:

```unse
lift2(divide, a, b)
```

can generate:

* infinities
* NaNs
* unstable oscillations
* extreme magnitudes

These values are preserved in UValues unless explicitly masked out.

The IDE allows inspection via:

```
printU(f)
plotU(f)
```

so instability is visible rather than hidden.

---

# **10. Summary: What the Runtime Is (and isn’t)**

### The UNS Runtime **is:**

* a vectorized complex-valued function engine
* a per-microstate evaluation machine
* a functional expression system
* a measurement framework
* a symbolic–numeric hybrid (through lifted operators)
* deterministic, noiseless, and side-effect-free

### The UNS Runtime **is not:**

* a probabilistic simulator
* a quantum simulator
* a language with mutable variables
* a classical programming language
* a graph rewrite system
* a symbolic algebra system

It's fundamentally an engine for exploring:

* distributed values
* measurement semantics
* functional transforms
* invariance properties
* structured signal behavior

All expressed through `.unse` programs.

---

