# **Lifted Operations**

### *Rebuilding Arithmetic Over Distributed Values*

In classical mathematics, numbers are single values and operations like `+`, `-`, `*`, `/`, `sin`, or `exp` act on those point-values directly.

But in the Universal Number Set (UNS), numbers are **functions over microstates**:

```
f : X → ℂ
```

This raises a natural question:

> **How do you add, multiply, or transform numbers that have structure?**

If numbers are multidimensional, distributed, or shaped differently across microstates, classical operations cannot act on them directly.

UNS solves this by **lifting** classical operations into the microstate universe.

This creates a consistent arithmetic system that:

* works for all UNS numbers
* preserves classical behavior
* extends naturally to non-classical values
* and remains fully self-consistent

Let’s explore how it works.

---

# 🧠 **1. Why “Lifting” Is Necessary**

Classical operators assume:

* numbers are singular
* values have no internal structure
* you always know the scope of the operation

But UNS values:

* vary across microstates
* can have partial domains
* can produce novel values
* may depend on states for interpretation

A classical operator like `sqrt(…)` has no idea how to act on:

```
f(x) = x² - 3x + 2
```

unless we tell it what to do at **each microstate**.

Lifting is the process of **bringing classical operations into the UNS universe** so they can act on functions instead of points.

---

# 🔼 **2. Unary Lift — Transforming One UNS Number**

A unary operation like `sqrt`, `sin`, or `log` acts on ONE number.

The lifted version is defined:

```
lift1(g)(u)(x) = g(u(x))
```

### Meaning:

* For each microstate `x`, apply the original function `g` to the UNS value at that microstate.
* The result is a **new UNS number**, also defined pointwise.

### Example:

Suppose:

```
u(x₁) = 4  
u(x₂) = 9
```

Then:

```
sqrtU = lift1(sqrt)
```

gives:

```
sqrtU(u)(x₁) = 2  
sqrtU(u)(x₂) = 3
```

One operator.
Applied in parallel.
Across all microstates.

This is the backbone of UNS arithmetic.

---

# 🔀 **3. Binary Lift — Combining Two UNS Numbers**

Binary operations take two arguments: `+`, `-`, `*`, `/`, `max`, etc.

UNS defines:

```
lift2(h)(u, v)(x) = h(u(x), v(x))
```

### Meaning:

* For each microstate
* Evaluate both functions
* Combine their values using the classical operator

### Example:

Let:

```
A(x) = x  
B(x) = 10 - x
```

Then:

```
addU = lift2(+)
mulU = lift2(*)
```

give:

```
addU(A, B)(x) = x + (10 - x) = 10  
mulU(A, B)(x) = x * (10 - x)
```

Every classical operation becomes a UNS operation “in parallel.”

---

# 🧩 **4. Lifted Arithmetic Follows Classical Rules (When Possible)**

Because lifted operations act microstate-by-microstate, they inherit classical behavior **whenever classical behavior applies**.

For constant functions:

```
const(a) +u const(b) = const(a + b)
```

For functional variation:

```
(f +u g)(x) = f(x) + g(x)
```

This guarantees:

* classical math is preserved
* distributed values behave predictably
* dimensional ambiguity does NOT affect computation
* all UNS operations remain consistent

UNS becomes a generalization of classical arithmetic — not a replacement.

---

# ⚠️ **5. What Happens When Classical Math Breaks?**

Some classical operations aren’t defined for certain inputs:

* dividing by zero
* taking `log(0)`
* taking square roots of negative reals (in ℝ)

In UNS, if we encounter a microstate `x` where the classical operation is undefined, UNS does *not* throw an error.

Instead, it creates a **novel value**:

```
novel(divide, (A(x), 0), x)
```

This allows:

* operations to remain total (always produce a result)
* undefined classical cases to be handled gracefully
* new number types to emerge when required
* computations to remain traceable

Novel values are covered in the next wiki page, but their introduction is one of the key motivations for lifted operations.

---

# 🧮 **6. Examples of Lifted Math**

### **Addition**

```
(A +u B)(x) = A(x) + B(x)
```

### **Multiplication (scalar-like behavior)**

```
(A *u B)(x) = A(x) * B(x)
```

### **Scalar multiplication (constant scaling)**

```
(A *s k)(x) = A(x) * k
```

### **Unary transforms**

```
sqrtU(A)(x) = sqrt(A(x))
logU(A)(x)  = log(A(x))
sinU(A)(x)  = sin(A(x))
```

### **Division (novel values may appear)**

```
divideU(A, B)(x) = 
    if B(x) ≠ 0: A(x) / B(x)
    else:        novel(divide, (A(x), 0), x)
```

These formulas make UNS operations fully transparent.

---

# 🔧 **7. Why Lifted Operators Matter**

Lifted operations give UNS:

### **➤ Mathematical Uniformity**

Every operation, from `+` to `tanh`, behaves consistently.

### **➤ Dimensional Independence**

Distributed numbers compute the same way regardless of dimension.

### **➤ Classical Compatibility**

Constant functions reduce perfectly to classical math.

### **➤ Extension Without Contradiction**

Undefined classical operations are handled cleanly.

### **➤ Computational Power**

UNS becomes capable of:

* algebra
* calculus-like behavior
* functional transformations
* symbolic computation

All grounded in simple microstate-wise rules.

---

# 🌟 **8. Summary: The Importance of Lifting**

Lifted operations are the machinery that makes UNS arithmetic possible.

They ensure:

* operations act on structured values gracefully
* classical mathematics is preserved as a subset
* distributed and multidimensional numbers remain internally consistent
* novel values arise only when forced by classical undefinedness

In short:

> **Lifted operations rebuild arithmetic for a universe where numbers have structure.**

This is what makes UNS not just a mathematical curiosity,
but a fully functional computational system.

---
