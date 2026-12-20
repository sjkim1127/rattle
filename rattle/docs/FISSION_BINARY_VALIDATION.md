# Independent binary validation with Fission

Rattle's verified backends and formal x86/Linux models offer an interesting opportunity for independent binary-analysis research. As a maintainer of [Fission](https://github.com/fission-systems/Fission), I propose exploring the following complementary workflow.

[Fission](https://fission-systems.dev) is an open-source, Rust-based binary analysis toolkit with disassembly, decompilation, emulation and execution-based verification. Its `verify` command compares the observable behavior of decompiled functions with the original machine code on selected inputs.

## Proposed experiment

1. Select small, trusted x86-64 Linux examples compiled by Rattle, with documented input and output contracts.
2. Analyze the resulting ELF executables using Fission and compare decompiled behavior with the original executable in its emulator.
3. Where both models support the relevant instructions and environment, compare execution observations against Rattle's formal x86 model.
4. Publish reproducible results, including unsupported operations, coverage limitations and any disagreements. [FreshBench](https://github.com/fission-systems/freshbench) may provide a useful starting point for organizing the evaluation.

This is a research proposal, not an implemented integration or a claim of formal equivalence. Execution-based checks complement, rather than replace, Rattle's formal proofs. No changes to Rattle's compiler, proof checker or trusted base are proposed here.

Further information: [Fission source](https://github.com/fission-systems/Fission) · [Documentation](https://docs.fission-systems.dev) · [Browser demo](https://studio.fission-systems.dev).
