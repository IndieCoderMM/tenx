---
name: sharpen
description: Rewrite a task prompt into a deeper version of the same task, not a bigger one — what a top professional would do, from raw material, with their methods, checked by something outside the agent and the user.
argument-hint: "<task or prompt>"
disable-model-invocation: true
---

# Sharpen

Make the task deeper, not bigger. The goal stays the same. The rewrite changes how
the work is done and how it is proven right.

**Input:** the argument; else the user's last request in this conversation. Read
the code, docs, or data the task names before you answer, so every answer below is
about this task, not the field in general.

## First, answer four questions

1. **What would a top professional in this field do here that the user is not
   asking for?** Name the steps, checks, or questions they would add. Leave out
   anything that widens the scope.
2. **What is the rawest material they would start from?** Name the primary source
   instead of what has already been digested: the data, logs, recordings, source
   code, spec, or measurements, not a summary, a ticket, or someone's reading of it.
3. **Which methods and tools would they use?** Name them specifically: the
   technique, the command, the library, the instrument.
4. **What, other than the agent or the user, would show the result is right?**
   Name the outside judge: a test, a benchmark, a reference implementation, a spec,
   real output, a measurement, a person who uses it.

Each answer is a few lines. If one doesn't apply, say why in one line.

## Then rewrite the prompt

Rewrite the user's prompt to ask for exactly that. The rewritten prompt:

- keeps the user's goal and scope;
- names the raw material to start from and where it is;
- names the methods and tools to use;
- names the outside judge, and says the work is not done until that judge
  passes;
- tells the agent to prototype any choice an experiment can settle, then
  recommend an option based on what it observed;
- lists the product or preference choices no experiment can settle, and leaves
  them to the user.

Give the rewritten prompt in one fenced block, ready to paste. Write it with
`craft:technical-writing`. Then ask whether to run it here.
