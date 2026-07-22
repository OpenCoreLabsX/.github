# Contributing to OpenCoreLabsX

Thank you for helping improve our open-source RTL IP cores.

## Before you start

- Search existing issues and pull requests for related work.
- Open an issue before large, architectural, or interface-changing contributions.
- Agree on expected behavior and verification scope before implementation.
- Keep each contribution focused on one logical change.

## Development workflow

1. Fork the target repository.
2. Create a branch from the repository's default branch.
3. Follow the existing RTL, testbench, and documentation style.
4. Add or update verification for all behavioral changes.
5. Run the repository's lint and simulation targets.
6. Open a pull request with a clear summary and test evidence.

## RTL expectations

- Write synthesizable SystemVerilog with explicit signal widths.
- Use nonblocking assignments for sequential logic.
- Avoid inferred latches, undocumented clock-domain crossings, and vendor-specific
  primitives unless the design explicitly requires them.
- Document reset behavior, register semantics, protocol timing, and parameters.
- Preserve backward compatibility unless an interface change has been discussed.

## Verification expectations

- Cover normal operation, reset, error handling, and relevant corner cases.
- Update UVM sequences, scoreboards, assertions, or coverage when behavior changes.
- Run lint and the relevant smoke/regression tests before opening a pull request.
- Include the exact commands and results in the pull request description.

## Commits and pull requests

- Use short, imperative commit subjects, for example:
  `[apb-i2c] Handle address NACK`.
- Keep commit history clean and avoid unrelated formatting changes.
- Link the related issue in the pull request.
- Explain what changed, why it changed, and how it was verified.
- Respond to review feedback with additional commits or an amended commit as requested.

## Licensing and provenance

Submit only work you created or have permission to contribute. Identify any adapted
code and preserve its license and attribution. Contributions are accepted under the
license of the target repository unless explicitly agreed otherwise.

