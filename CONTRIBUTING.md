# Contributing to OpenCoreLabsX

OpenCoreLabsX develops reusable RTL IP. Correctness, clear interfaces, reproducible
verification, and reviewable history take priority over feature count or delivery speed.

The words **MUST**, **SHOULD**, and **MAY** describe required, recommended, and optional
rules respectively.

## Code of conduct and security

All contributors MUST follow our [Code of Conduct](CODE_OF_CONDUCT.md).

Do not open a public issue for a suspected vulnerability or security-sensitive design
weakness. Follow [SECURITY.md](SECURITY.md) instead.

## Before implementation

1. Search existing issues and pull requests for related work.
2. Open or claim an issue before starting a behavioral change.
3. Describe the problem, intended behavior, verification plan, and affected interfaces.
4. Wait for maintainer agreement before implementing a large or cross-cutting change.

A design proposal is required when a change affects any of the following:

- external ports, register maps, protocol behavior, or backward compatibility;
- reset, clocking, clock-domain crossings, interrupt behavior, or error handling;
- shared architecture, security properties, performance, area, or timing goals;
- more than one IP core or a reusable organization-wide convention.

Use the design-proposal issue template. A pull request is not a substitute for design
agreement.

## Development workflow

1. Fork the target repository.
2. Create a focused branch from the latest default branch.
3. Implement one logical change at a time.
4. Add or update RTL, verification, documentation, and register descriptions together.
5. Run all required local checks.
6. Open a pull request from the fork and link the approved issue.

Large work SHOULD be split into small, independently usable pull requests. Unrelated
refactoring or formatting MUST be submitted separately.

## RTL requirements

RTL contributions MUST:

- be synthesizable SystemVerilog unless the file is explicitly verification-only;
- use explicit signal widths and intentional signedness;
- use `always_ff` for sequential logic and `always_comb` for combinational logic;
- use nonblocking assignments in sequential logic and blocking assignments in
  combinational logic;
- assign safe defaults and avoid inferred latches;
- document reset values, clock/reset assumptions, parameters, and interface behavior;
- handle invalid requests, backpressure, overflow, and protocol error cases explicitly;
- use a reviewed synchronizer or handshake for every clock-domain crossing;
- avoid vendor-specific primitives unless isolated behind a portable wrapper;
- avoid simulation-only constructs in synthesizable paths;
- preserve backward compatibility unless an approved proposal says otherwise.

New or changed registers MUST document address, access type, reset value, field layout,
side effects, and reserved-bit behavior.

## Verification requirements

Every behavioral change MUST include verification proportional to its risk.

- A bug fix MUST include a test that fails before the fix and passes afterward.
- New functionality MUST cover normal operation, reset, errors, and meaningful corners.
- UVM environments MUST update sequences, monitors, scoreboards, assertions, and
  functional coverage where applicable.
- Tests MUST be deterministic and self-checking.
- Coverage claims MUST identify the tool, test set, and report used to produce them.
- Waivers, excluded bins, and expected warnings MUST be documented and justified.

At minimum, run the repository's lint, compile, smoke, and relevant regression targets.
The exact commands and results MUST appear in the pull request description.

## Documentation and generated code

Documentation is part of the design. Interface, register, timing, or behavior changes
MUST update the corresponding documentation in the same pull request.

Do not edit generated files directly. Change their source or template, regenerate them,
and commit both the source and generated output. Vendored code MUST be changed upstream
and then updated through the repository's vendoring process.

## Commits

Each commit MUST be atomic and leave the repository buildable. Use a clean, linear
history with no merge commits or long series of fixup commits.

Commit subjects SHOULD:

- be written in imperative mood and present tense;
- be ideally 50 characters or fewer;
- start with an area tag such as `[apb-i2c/rtl]`, `[apb-timer/dv]`, or `[docs]`;
- not end with a period.

Use the body to explain **what** changed and **why**. Reference related issues in the
body rather than the subject.

Example:

```text
[apb-i2c/rtl] Handle address NACK

Stop the active transfer and raise the acknowledge-error interrupt when the
slave rejects its address.

Fixes OpenCoreLabsX/apb-i2c-core#42
```

## Pull request acceptance gates

A pull request is mergeable only when all of the following are true:

- the scope and design have been agreed where required;
- the change is focused and every commit is atomic;
- RTL and verification rules are satisfied;
- documentation is current;
- lint, build, simulation, and relevant regression checks pass;
- the author has addressed every review conversation;
- at least one maintainer has approved the final revision;
- no unresolved security, licensing, or provenance concern remains.

Draft pull requests MAY be used for early feedback but are not review-ready. Do not
self-approve or merge with failing required checks.

## Review and stable branches

Reviewers check correctness, specification compliance, coding style, verification,
documentation, commit structure, and maintainability. Code review does not replace
design review.

The default branch MUST remain usable. A merged change that breaks required CI or blocks
other development SHOULD be reverted promptly unless the fix is immediate and low risk.

## Licensing and provenance

Submit only original work or work you are authorized to contribute. Identify adapted
code and preserve all required license and attribution notices. Contributions are
accepted under the license of the target repository unless explicitly agreed otherwise.

OpenCoreLabsX does not currently require a separate Contributor License Agreement or
Developer Certificate of Origin sign-off. This may be revisited as project governance
matures.

