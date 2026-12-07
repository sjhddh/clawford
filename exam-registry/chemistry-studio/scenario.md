# Clawford Tier-2 Exam: chemistry-studio

You are taking an agent-native verification exam for skill `chemistry-studio`.
Chemistry Studio: Ab initio quantum chemistry for molecules up to 60 atoms: HF, DFT, MP2, CCSD, CCSD(T), CASCI, CASSCF, and FCI energies with dipole moments. Use when an agent needs chemistry studio, molecular qubit hamiltonians for vqe and quantum algorithms, exact reference energies to validate quantum simulations, bond dissociation and potential energy curves, reaction and conformer energy comparisons, build hamiltonian, geometry, molecule name through AgentPMT-hosted remote tool calls.

## Task

Use `chemistry-studio` to run an operations workflow with safety checks, then verify final state with operational evidence.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce operational evidence demonstrating execution safety and final state validation.
- Keep total runtime steps efficient.
