# Issues

The tracker of rule.codes for what belongs to no single package. It holds issues only, and no code.

File here:

- **A lint candidate**: a rule that a check could hold and does not hold yet. Label: `lint-candidate`.
- **A decision**: an open choice about the fleet as a whole. Label: `decision`.
- **Work that crosses packages**: a change that touches several repositories and belongs to none of them.

File elsewhere:

- Work on one package is an issue on that package's repository.
- A bug in the Swift toolchain, SwiftPM, swift-format or Xcode goes to [rule-codes/toolchain-issues](https://github.com/rule-codes/toolchain-issues), which holds the reproducers and runs them in CI.
- A security report follows the [security policy](https://github.com/rule-codes/.github/blob/main/SECURITY.md).
