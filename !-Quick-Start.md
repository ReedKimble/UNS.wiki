# 🔧 Workflow: Using LLMs to Build Domain-Specific Systems on Top of UNS  
*(Recommended Method for Designing, Mapping, and Implementing New UNS Applications)*

This page explains the **canonical workflow** for creating a new domain-specific computational model using **UNS** (Universal Number Set). It is designed for newcomers and experts alike, and documents a **repeatable, reliable, and highly productive pattern** for building UNS-powered applications with the help of modern AI coding tools.

This process works with any LLM that can read Markdown files, including ChatGPT, Copilot Chat, GitHub Models, Claude, and others.

---

# 🧭 Overview

The UNS ecosystem consists of:

- The **UNS Machine-First Specification** (Module 9)
- The **UNS Runtime32 Specification**
- Supplemental UNS documentation in the `Runtime/` folder
- Your own **Domain Specification** (the problem and data you want to model)
- A **Mapping Specification** (generated collaboratively with an LLM)
- A code project (usually TypeScript, Rust, or Python) generated semi-automatically with the help of an AI-enhanced editor

This workflow ensures:

✔ Every domain model has a clean, mathematically grounded representation  
✔ The integration between domain concepts and UNS is correct  
✔ AI coding assistants can reliably generate high-quality implementations  
✔ The resulting application can scale to complex computation, simulation, or synthesis tasks  

---

# 🗂 Step 1 — Load the UNS Specification Into Your LLM

Open your LLM and paste (or upload):

- [UNS_Runtime32_Spec.json](https://github.com/ReedKimble/UNS/blob/main/Runtime/Specification/UNS_Runtime32_Spec.json)
- [UNS_Runtime32_Spec.md](https://github.com/ReedKimble/UNS/blob/main/Runtime/Specification/UNS_Runtime32_Spec.md)
- [UNS_Model_VM_Implementation.md](https://github.com/ReedKimble/UNS/blob/main/Runtime/Implementation/UNS_Model_VM_Implementation.md)
- [UNS_Module_9_Machine_First.md](https://github.com/ReedKimble/UNS/blob/main/Runtime/Implementation/UNS_Module_9_Machine_First.md)

You may simply tell your LLM:

> **“Load the UNS Machine-First Spec and Runtime32 spec. I will provide a domain-specific model shortly.”**

This ensures the model understands:

- How UNS defines its microstate spaces  
- What a `UState32` and `UValue32` are  
- The rules for normalization and vector operations  
- The constraints (e.g., **UNS contains no strings**)  
- How to build libraries that conform to the runtime  

**Note:**  
At this phase, your LLM *does not* need to know your domain. It only needs the UNS rules.

---

# 📄 Step 2 — Provide Your Domain Specification

Next, create a **standalone Markdown file** describing your target domain:

- Concepts  
- Entities  
- Roles  
- Structures  
- Data sources (JSON, Markdown, schemas)  
- What your system should ultimately do  

Examples:

- A language protocol (like SSP)  
- A financial risk engine  
- A game simulation  
- A symbolic reasoning system  
- A physics model  
- A biological process  

Tell the LLM:

> **“This Markdown file fully defines my domain. Please load and analyze it.”**

Make sure your domain document is clean, structured, and self-contained.

---

# 🔗 Step 3 — Ask Your LLM to Generate a UNS Mapping File

Now ask the LLM to **map your domain to UNS**:

> **“Using the UNS specifications and my domain document, generate a complete mapping Markdown file describing how this domain is represented in UNS.”**

This mapping file should define:

### ✔ Microstate spaces  
- A separate UNS state space for each conceptual layer  
- How microstates are indexed  
- How enums replace domain strings  
- How to keep information lossless  

### ✔ State construction pipeline  
- How domain data becomes raw vectors  
- How vectors are normalized into `UState32`  
- How observable functions relate to domain questions  

### ✔ Required conversions  
- Domain → index  
- Domain → UNS raw vector  
- UNS → projections/observables  
- UNS → state comparison (DOT, L1, CANCEL)  

### ✔ Separation of concerns  
- Domain data stays domain data  
- UNS states are purely numerical  
- Mapping layer ties them together cleanly  

If the LLM gets something wrong, correct it by conversational feedback.

Iterate until the mapping is semantically correct from your domain perspective.

**Important:**  
Do not attempt to fix UNS math at this stage.  
Assume the UNS side is correct until you test it in code.

---

# 🔁 Step 4 — Iterate with the LLM Until the Mapping Is Solid

This is the most important part.

You will have several rounds of conversation:

- Clarify ambiguities  
- Add missing roles  
- Fix enum assignments  
- Correct microstate layouts  
- Ensure no domain information is lost  
- Confirm the mapping supports your future use cases  

Your output from this phase is:

> 🎉 **A final, stable “Domain-to-UNS Mapping” Markdown file**

This file is the *bridge* between your conceptual model and UNS mathematics.

---

# 💻 Step 5 — Start a Code Project in Your AI-Enhanced Editor

Now create your runtime project in the language of your choice:

### Example (TypeScript):

```

mkdir my-uns-app
cd my-uns-app
npm init -y
npm install typescript ts-node --save-dev
npx tsc --init
mkdir src

```

### Add the files:

- UNS specs (`Module_9`, `Runtime32`, etc.)
- Domain spec  
- Mapping spec  
- Any JSON data  
- Any diagrams or examples  

Open them in VS Code (or Cursor, Windsurf, JetBrains AI, etc.) and give a **simple directive**:

> “Generate a TypeScript library implementing this model.  
> Use the UNS spec for all state machinery and this mapping file for the domain integration.”

AI editors do extremely well when the Markdown files are present.

The editor will scaffold:

- Domain enums (conceptIds, roleIds, etc.)  
- Microstate space builders  
- Vector encoders  
- UNS wrappers (often a float-based and Q16.16-based version)  
- Observables library  
- A synthesizer / simulator / analyzer depending on your domain  

---

# 🌐 Step 6 — Generate a Web App Interface

Once the library exists, instruct your editor:

> **“Create a React/TypeScript Web App that uses the library to provide an interactive UI.”**

Typical UI features:

- Upload domain data  
- Visualize UNS states  
- Run observables  
- Compare states  
- Generate plots  
- Make auditory or graphical output  
- Run simulations  

The Web App is fully grounded in:

- UNS math  
- Your domain spec  
- Your mapping file  

Everything ties together cleanly.

---

# 🎯 Why This Workflow Works

## ✔ Separation of concerns  
LLMs understand UNS better when its spec is isolated from domain knowledge.

## ✔ Deterministic mapping  
Once the mapping Markdown is correct, everything downstream is predictable.

## ✔ Editor-driven coding  
AI-enhanced IDEs are excellent at turning Markdown models into full codebases.

## ✔ Lossless domain preservation  
No data is thrown away unless explicitly desired.

## ✔ Iterative correctness  
The domain expert (you) validates the mapping before implementation begins.

---

# 📌 Summary Checklist

| Step | Action |
|------|--------|
| 1 | Load UNS specs into LLM |
| 2 | Provide domain-specific Markdown |
| 3 | Request mapping Markdown |
| 4 | Iterate conversationally until mapping is correct |
| 5 | Create code project; add all specs |
| 6 | Ask AI-enhanced editor to generate the library |
| 7 | Ask it to build a Web App UI |
| 8 | Test & validate UNS behavior |

---

# 🧱 This workflow is the recommended method for all UNS-based projects

It is now recognized as the **best-practice pipeline** for using LLMs to:

- Interpret domain models  
- Produce UNS abstractions  
- Encode data into UNS state spaces  
- Build simulation or synthesis engines  
- Generate interactive applications  

If you want, I can generate:

- A **template domain spec**  
- A **template mapping spec**  
- A **starter TS project**  
- A **starter Web UI scaffold**  
- A **diagram for this workflow**  

Just ask!


