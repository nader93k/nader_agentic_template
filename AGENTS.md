# Agent Guide

Start with [README.md](README.md).

## Spec-Driven Development

This repository follows the principles of spec-driven development. Read the [specifications](spec/) before changing the code. Document each change in the relevant specification before implementing it.

The repository uses the following types of specifications.

- [**Requirements**](spec/feature_example/requirements.md) define what the system must deliver. Limit them to core requirements and behaviours. Keep them concise, avoid unnecessary changes, and ensure thorough human review.
- [**Design**](spec/feature_example/design.md) describes how the system will meet the requirements. Keep the file as short as possible while explaining the key decisions and the reasons behind them. Design specifications also require human review, but the review can be less extensive than for requirements.
- **Tests** describe how to test each feature. You can include sample inputs and expected outputs to support test-driven development. Test specifications need only guide the agent in writing tests, so they can be less rigorous than traditional tests.
- [**Edge cases**](spec/feature_example/edge_cases.md) (optional) describe how the system should behave in unusual situations or at a boundary. Include them when the expected behaviour is unclear from the requirements.

As a rule of thumb, an agent should be able to deliver the exact behaviour and quality expected of the product using only the contents of `spec/`.

Keep specifications concise by omitting details that a frontier model can reasonably infer from context at runtime.

Split specifications into separate Markdown files and subfolders under `spec/` as needed to keep each file focused and easy to read.

## Values

Apply these principles to every change in this repository.

- **Minimalism.** Use only as much code and text as the task requires.
- **Simplicity.** Choose the simplest design that fits our setup.
- **Practicality.** Keep code and documentation concise without sacrificing quality or readability.
- **README readability.** Start every bullet point in `README.md` with the subject in bold.
- **Spec readability.** Use short bullets throughout `spec/`. Start each with a bold subject followed by an em dash, as in `- **Subject** — Short statement.`
- **Comments.** Explain what the code alone cannot convey, such as the reason for a decision, a constraint, or the meaning of a complex regular expression. If a specification already states a rule, link to it instead of repeating it in a comment.
- **Precision.** Use exact names and numbers, and make precise claims. Avoid vague wording.
- **Security.** We value software security and correct access control.
- **Rigour.** Test and verify your work before declaring it complete.
