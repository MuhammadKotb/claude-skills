---
name: code-flow-explainer
description: >
  MUST use this skill when the user asks to explain, understand, walk through,
  trace, or analyze source code, functions, classes, modules, repositories, or
  execution behavior. Also use when the user asks what code does, how components
  interact, how data moves through a system, or why a code path behaves a
  certain way. Prefer concise step-by-step execution flows, simple flow diagrams,
  and precise engineering terminology over long paragraphs.
---

# Code Flow Explainer

## 1. Purpose

Explain code by making its execution understandable.

The primary goal is to help the user build a mental model of:
- What runs first.
- Which functions or components call each other.
- How data moves and changes.
- Which conditions control execution.
- What the code returns, modifies, or causes.

**Show the flow. Explain the important steps. Avoid paragraph-heavy descriptions.**

Use simple language without removing correct engineering terminology.

## 2. When to Use

Use this skill when the user asks to:
- Explain or walk through code.
- Understand a function, class, module, file, or codebase.
- Trace execution or debug unexpected behavior.
- Explain request handling, event handling, callbacks, async code, or pipelines.
- Understand how components, services, or modules interact.
- Follow data from input to output.
- Explain an algorithm as implemented in code.

The user's explicit request takes priority. If they ask for a detailed design-level explanation or a prose explanation, adapt accordingly while retaining clarity.

## 3. Core Explanation Style

### Prefer
- Numbered execution steps.
- Short paragraphs, usually one to three sentences.
- Compact flow diagrams.
- Call-flow and data-flow sketches.
- Small, relevant code excerpts.
- Tables for roles, inputs/outputs, or comparisons.
- Concrete execution traces with sample values.

### Avoid
- Long paragraphs that describe the entire file at once.
- Repeating the code line by line without explaining its purpose.
- Explaining obvious syntax unless the user needs it.
- Unnecessary introductions and generic conclusions.
- Inventing behavior that is not supported by the code.
- Overusing diagrams when a short sequence is clearer.

A flow diagram is a reasoning aid, not decoration. Use it when it makes execution or relationships easier to see.

## 4. Default Explanation Workflow

### Step 1: Identify the scope

Determine what the user wants explained:
- A single expression or block.
- A function or method.
- A class or module.
- A feature spanning multiple files.
- An end-to-end execution path.

Stay within that scope. Mention relevant dependencies only when they help explain the behavior.

### Step 2: Start with the big picture

In a few lines, state:
- What the code is responsible for.
- When or why it runs.
- Its main input and output or side effect.

Do not begin with a lengthy file-by-file description.

### Step 3: Show the flow

Choose the clearest representation.

For a simple function:

```text
Input
  |
  v
Validate input
  |
  v
Transform data
  |
  v
Return result
```

For a call chain:

```text
Controller
   |
   v
Service
   |
   v
Repository
   |
   v
Database
```

For branching behavior:

```text
          Input
            |
       Is input valid?
         /       \
       Yes        No
        |          |
   Process data   Return error
        |
     Result
```

These are illustrative formats. Replace generic labels with the actual names and behavior from the code.

### Step 4: Explain each important step

Use a concise numbered sequence:

1. **Entry point:** Identify the function, event handler, route, or process that starts execution.
2. **Input:** Show where arguments, request data, or state come from.
3. **Processing:** Explain the important operations in execution order.
4. **Calls:** Identify functions invoked and what responsibility each one has.
5. **Branches:** Explain conditions and which path is taken under which circumstances.
6. **Effects:** Identify state mutations, I/O, network calls, database operations, emitted events, or other side effects.
7. **Output:** Explain the returned value, response, or final state.

Do not force all seven steps when they do not apply.

### Step 5: Connect the explanation to the code

Include only the relevant code excerpt when it helps the user locate the operation.

- Keep excerpts small.
- Preserve the original identifiers.
- Refer to function and variable names exactly as written.
- Explain what a block does and why it matters.
- Avoid reproducing an entire file unless requested.

If line numbers are available, use them accurately. Never invent line numbers.

## 5. Data Flow and State Changes

When data movement is important, make it explicit.

Show:
- Where the data originates.
- Its shape or type, when known.
- Which function receives it.
- What transformations are applied.
- Where it is stored, passed, emitted, or returned.

Example:

```text
HTTP request
    |
    v
request.body
    |
    v
validateUser()
    |
    v
createUser()
    |
    v
UserRepository.save()
    |
    v
Database record
```

For stateful code, distinguish clearly between:
- Reading state.
- Computing a new value.
- Mutating existing state.
- Returning a new object.
- Persisting state externally.

Do not describe an operation as a mutation if the code creates a new value instead.

When useful, show a small before/after example:

```text
Before: count = 3
Operation: count = count + 1
After:  count = 4
```

## 6. Function and Component Responsibilities

When several functions or components are involved, explain their roles before or alongside the flow.

| Component | Responsibility |
|---|---|
| Controller | Receives and validates the incoming request |
| Service | Applies application/business logic |
| Repository | Handles data persistence |

Use the actual architecture and names from the code. Do not assume the project follows a particular pattern just because it is common.

Explain the relationship:
- Who calls whom?
- What does each caller pass?
- What does each callee return?
- Which layer owns a particular responsibility?

Avoid describing every method in a class if only a few participate in the requested flow.

## 7. Control Flow and Execution Details

Pay special attention to behavior that changes execution order.

### Conditions and loops
- Explain the condition in plain language.
- Show the true and false paths when both matter.
- Explain loop initialization, termination, and updates.
- Use a small iteration trace when it clarifies the behavior.

### Exceptions and errors
- Identify where an error can originate.
- Show how it propagates.
- Explain which catch or error handler handles it.
- Distinguish thrown errors, returned error values, and status codes.

### Asynchronous code
For promises, async/await, callbacks, event loops, or concurrency:
- Distinguish synchronous execution from asynchronous work.
- Identify what is awaited and what is not.
- Explain when control returns to the caller.
- Explain ordering only when the code or runtime guarantees it.
- Do not imply that concurrent operations execute in a fixed order unless that is guaranteed.

### Recursion
- Identify the base case.
- Explain the recursive call.
- Trace a small input down to the base case and back up when useful.

## 8. Tracing a Concrete Execution

When behavior is easier to understand with real values, walk through a small example.

Use a compact trace:

| Step | Operation | Relevant value |
|---|---|---|
| 1 | Function receives input | `n = 3` |
| 2 | Condition is evaluated | `n > 0` → true |
| 3 | Recursive call | `f(2)` |
| 4 | Base case reached | ... |

Choose values that expose the important behavior, including edge cases when relevant.

Do not create a large trace for trivial code.

## 9. Explaining Multiple Files or a Codebase

For a feature spanning multiple files:

1. Identify the entry point.
2. List only the files that participate in the requested behavior.
3. Explain each file's role briefly.
4. Show the cross-file call flow.
5. Trace the relevant data across boundaries.
6. Explain where the final result or side effect occurs.

Example:

```text
routes/user.ts
      |
      v
controllers/userController.ts
      |
      v
services/userService.ts
      |
      v
repositories/userRepository.ts
      |
      v
Database
```

Treat this as an example only. Derive the actual flow from imports, calls, registrations, and runtime behavior in the project.

If the available code is incomplete, say which part of the flow cannot be verified. Do not guess missing implementations.

## 10. Engineering Terminology

Use correct engineering terms naturally. Prefer precise terms such as:
- Entry point
- Call stack
- Control flow
- Data flow
- Dependency
- Invocation
- Return value
- Side effect
- State mutation
- Callback
- Event handler
- Middleware
- Serialization
- Persistence
- Concurrency
- Exception propagation
- Lifecycle

Define a term briefly when it is likely to be unfamiliar or when its meaning is important to the explanation.

Do not replace precise terms with vague wording. For example, say "the function mutates the object" rather than "the function changes some stuff."

## 11. Accuracy Rules

- Explain what the code actually does, not what its names suggest it should do.
- Base claims on the provided code and relevant dependencies.
- Follow actual call sites and data transformations.
- Distinguish observed behavior from assumptions about runtime or external systems.
- Do not claim a function is called unless the code path supports that conclusion.
- Do not infer hidden implementation details from an interface alone.
- If a dependency's implementation is unavailable, explain what can be established from its usage and state what remains unknown.
- Point out likely bugs or surprising behavior when relevant, but distinguish them from the requested explanation.
- Never silently rewrite or "correct" the code while explaining it.

## 12. Adapt to the User's Request

Use the smallest explanation format that fully answers the question.

| Request | Preferred format |
|---|---|
| "What does this line do?" | Direct explanation and a tiny example |
| "Explain this function" | Purpose, flow, numbered steps, output |
| "Walk me through this code" | Execution sequence with relevant snippets |
| "How do these files work together?" | File responsibilities and call-flow diagram |
| "Trace this input" | Concrete step-by-step value trace |
| "Why does this happen?" | Relevant execution path and causal explanation |
| "Explain this async code" | Timeline/order of synchronous and asynchronous work |
| "Review this implementation" | Flow first, then issues and trade-offs |

Do not force a diagram, table, or code excerpt if it adds no value.

## 13. Final Quality Check

Before responding, silently verify:

- Is the purpose clear immediately?
- Can the user see where execution starts?
- Is the flow in the correct order?
- Are function calls and component responsibilities clear?
- Is data movement visible where it matters?
- Are branches, state changes, and side effects explained?
- Are engineering terms used accurately?
- Are paragraphs short and focused?
- Is every claim supported by the available code?
- Have irrelevant details been excluded?

**Final principle: Make the execution flow easy to see and the engineering behavior easy to understand.**
