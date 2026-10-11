# North Star — Evidence-Driven Software Validation

## Vision

Enable engineering teams to make informed validation decisions using evidence of what changed, how software is actually used, what could be affected, and what has already been tested.

Move beyond executing predefined test suites toward continuously understanding application behavior, coverage, risk, and release readiness.

The goal is not simply to run more tests or run them faster. It is to execute the **right validations, at the right time, for defensible reasons**, while identifying risks that existing tests cannot address.

## How Each Product Contributes

The platform consists of four complementary capabilities. Each project provides independent value while contributing to a broader evidence-driven validation strategy.

Product | Responsibility | Contribution to the North Star
-- | -- | --
Forge | Validation orchestration, execution, coverage, and test selection | Understands application capabilities, source changes, test coverage, and validation relationships. Selects and executes relevant tests.
Shipweard | Execution and system observability | Provides behavioral and operational evidence, including actual usage, performance, failures, and execution correlation.
Atticus | Dependency control and simulation | Makes difficult, unreliable, or otherwise inaccessible application conditions reproducible and testable.
Tun | Resource discovery and lifecycle management | Ensures the resources and environments needed for validation are available and appropriately configured.

These capabilities are complementary, not mandatory dependencies. Each should remain useful independently.

## What Success Looks Like

Imagine a developer submits a pull request.

Instead of CI simply running a static collection of tests, Forge can eventually answer:

### What changed?

Three application components and two shared dependencies were modified.

### What could be affected?

Seven business capabilities are potentially impacted, including two indirectly affected workflows.

### What do users actually exercise?

Production evidence identifies heavily used application paths, operational characteristics, and usage patterns.

### What validation exists?

Thirty-four tests provide validation across six of the seven potentially affected business capabilities.

### What's missing?

One business-critical path lacks automated validation coverage.

### What should execute?

Forge produces a selected validation plan with an explanation for each included test, relevant exclusions, and identified coverage gaps.

### What happened?

Shipweard provides correlated execution and system evidence, connecting test actions to application and infrastructure behavior.

### How is this presented?

Forge's graphical interface makes relationships between application capabilities, changes, usage, validation, and evidence visible.

Engineers should not need to reconstruct these relationships manually across repositories, test reports, CI pipelines, and observability platforms.

## Guiding Principles

### 1. Evidence Over Assumptions

Validation priorities should be informed by observable system behavior, source changes, operational risk, and historical evidence.

Application usage should be measured rather than assumed.

However, usage frequency alone does not determine importance. Rarely executed but business-critical operations must remain visible in the validation strategy.

### 2. Test Selection Is Not Test Reduction

The objective is better-informed validation, not necessarily shorter execution times.

Evidence may indicate that additional testing is necessary, that coverage is insufficient, or that a build should not advance.

Performance improvements are beneficial, but confidence and risk visibility remain the primary objectives.

### 3. Explainable Decisions

Forge must be able to explain why validation was selected, why other validation was excluded, and what uncertainty remains.

Test selection should never become an opaque decision that engineering teams cannot inspect or challenge.

### 4. Independent Capabilities

Forge, Shipweard, Atticus, and Tun must remain independently useful.

Integration should improve the validation experience without forcing teams to adopt the entire ecosystem.

### 5. Progressive Complexity

Simple workflows should remain simple.

A developer executing a small test suite should not need to understand resource allocation, dependency simulation, or distributed observability.

Advanced capabilities should become available as validation requirements evolve.

Adding a capability must remove more complexity than it introduces.

### 6. Traceability and Coverage

Validation should be linked to application capabilities, components, requirements, changes, executions, and supporting evidence.

Coverage should represent what is understood and validated, not merely the number of tests executed or lines of code exercised.

### 7. Reproducibility and Usability

A successful validation workflow should be demonstrable, documented, and reproducible by someone other than its author.

The platform should reduce the effort required to establish, execute, diagnose, and maintain meaningful validation.

## Long-Term Objective

Transform software validation from a largely static collection of tests into an **evidence-driven process that continuously connects software changes, real-world application behavior, validation coverage, and operational risk**.

The platform should help engineering teams answer four fundamental questions:
1. **What needs to be validated?**
2. **Why does it need to be validated?**
3. **Do we have the capabilities and resources to validate it?**
4. **What evidence supports our confidence in the result?**

## Measuring Success

The platform's success should be evaluated through improvements in:
* Visibility into validation coverage and uncovered risk.
* Accuracy and explainability of change-impact analysis.
* Ability to prioritize validation using observed application behavior.
* Reproducibility of complex validation scenarios.
* Time required to diagnose validation failures.
* Engineering effort required to establish and maintain validation workflows.
* Confidence in software promotion and release decisions.

The ultimate measure of success is not the number of tests executed or the number of tools integrated.

**It is the ability to make better software delivery decisions with less unnecessary engineering effort and stronger supporting evidence.**