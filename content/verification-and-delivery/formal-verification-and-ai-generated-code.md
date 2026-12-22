---
title: "Formal Verification and AI-Generated Code"
tags:
  - ai-engineering
  - formal-verification
  - software-verification
  - specifications
  - ai-agents
last_verified: "2026-12-22"
---

# Formal Verification and AI-Generated Code

[Learning roadmap](../../ROADMAP.md)

Formal verification uses mathematical reasoning to establish that a program or a model of a system satisfies specified properties under stated assumptions.

The reason this matters for AI-assisted software engineering is simple: we increasingly delegate implementation to agents whose output we cannot accept solely on the strength of their explanations. Formal verification offers a way to establish correctness independently of the model that generated the code. We can potentially delegate both implementation and the construction of proofs, while using a separate verification tool to check their validity.

Formal verification is not a new discipline. C. A. R. Hoare's [An Axiomatic Basis for Computer Programming](https://sites.cs.ucsb.edu/~kemm/courses/cs266/acmhoare69.pdf) (1969) established a foundational approach to reasoning about program properties using logic. What AI changes is the potential cost of producing the implementations, annotations and proofs that previously demanded substantial specialist effort.

## From testing to proof

Imagine a small inventory reservation service. Given the amount of stock available and the amount requested, it must reserve as much of the request as possible without exceeding the available stock. Both inputs are non-negative.

A coding agent could implement the operation in PHP:

```php
function reserve(int $available, int $requested): int
{
    return min($available, $requested);
}
```

It might then write these PHPUnit assertions:

```php
$this->assertSame(3, reserve(10, 3));
$this->assertSame(5, reserve(5, 10));
$this->assertSame(0, reserve(0, 3));
$this->assertSame(0, reserve(10, 0));
```

These are useful tests, but passing them establishes that the implementation behaves as expected for four particular inputs. Even a much bigger test suite does not automatically establish that the result never exceeds available stock.

Formal verification asks a different question: can we prove that the implementation satisfies this property for every permissible input, given the program's modeled semantics?

A proof can reason symbolically about the input values without enumerating every possible combination. Some formal verification techniques do explore a state space exhaustively, but others establish results deductively. Formal verification should not be confused with simply running a very large number of tests.

The PHP function and tests above, and all code examples below, are illustrative. They were not executed as part of this learning session.

## Contracts and proof obligations

[Dafny](https://dafny.org/latest/OnlineTutorial/guide) is a verification-aware programming language that makes program contracts explicit. Here is the reservation example in Dafny 4 syntax:

```dafny
method Reserve(available: int, requested: int)
    returns (reserved: int)

    requires available >= 0
    requires requested >= 0

    ensures reserved >= 0
    ensures reserved <= available
    ensures reserved <= requested
    ensures reserved ==
        (if available >= requested
         then requested
         else available)
{
    if available >= requested {
        reserved := requested;
    } else {
        reserved := available;
    }
}
```

The implementation describes how to compute the result. The contract describes what the result must satisfy.

- A **precondition** (`requires`) states what the caller must establish before using the method.
- A **postcondition** (`ensures`) states what the method guarantees upon returning, assuming the preconditions hold.
- A **proof obligation** is a logical statement that must be established to justify the requested guarantee.

The preconditions are important. This method does not promise meaningful behavior for negative quantities. At a verified call site, Dafny requires the caller to establish the method's preconditions. An unverified PHP or TypeScript caller would still need appropriate input validation or other evidence that it satisfies the contract.

Dafny converts program statements and specifications into logical verification conditions and uses Z3, an SMT (Satisfiability Modulo Theories) solver, to discharge them. An SMT solver reasons about logical formulas over domains such as integers, arrays and other supported theories. For details, see [Dafny's verification optimization documentation](https://dafny.org/latest/VerificationOptimization/VerificationOptimization).

The tool does not necessarily need an explicitly written proof for every condition. Many straightforward obligations can be established automatically; more difficult ones may need annotations, intermediate assertions or lemmas.

### How the reasoning works

Consider this particular postcondition:

```dafny
ensures reserved <= available
```

In the first branch, the verifier knows that `available >= requested` and that the result is `requested`. The inequality follows directly.

In the second branch, the result equals `available`, so the inequality holds there too.

This shows how the property follows regardless of the actual non-negative input values. The proof is about all modeled executions satisfying the input assumptions, not just a collection of examples.

If an agent accidentally reversed the two assignments, the function would return the maximum rather than the minimum. The stated contract would be violated for some valid inputs. A sound verifier should reject the implementation without needing a hand-written test for the specific failure.

### Partial and total correctness

Hoare logic expresses a common form of program reasoning as a triple:

```text
{P} C {Q}
```

Here, P is a precondition, C is a program and Q is a postcondition.

**Partial correctness** means that if P holds before execution and C terminates normally, Q holds afterwards. It does not by itself prove that execution terminates.

**Total correctness** adds a termination guarantee, within the applicable model and assumptions.

The distinction matters: an implementation that loops forever may never produce an incorrect result, but it does not fulfill a requirement to return an answer. Similarly, memory safety and functional correctness are distinct properties. A program may be safe to execute while computing the wrong business result.

### Invariants and harder proofs

The reserve function has only two simple branches. Loops, mutable state and larger methods introduce additional reasoning challenges.

A **loop invariant** is a property that must hold before the loop starts and be preserved by each iteration. Together with the loop's exit condition, it allows the verifier to establish properties without analyzing every possible number of iterations separately. A termination argument, often expressed as a decreasing quantity, can additionally establish that the loop finishes.

The [Dafny tutorial](https://dafny.org/latest/OnlineTutorial/guide) explains this technique in detail. It is related to the way we reason about business and architectural invariants, although a prose invariant in an engineering document is not automatically a machine-checked proof.

Failure to verify does not always mean there is a bug. The implementation may be incorrect, but the verifier can also lack an important invariant or proof hint, or exceed its available time or resources. Treat an unproved obligation as missing evidence, not automatically as a demonstrated counterexample.

## The most important trap: proving the wrong thing

Suppose we weaken the reservation specification:

```dafny
method Reserve(available: int, requested: int)
    returns (reserved: int)

    requires available >= 0
    requires requested >= 0

    ensures reserved >= 0
    ensures reserved <= available
    ensures reserved <= requested
{
    reserved := 0;
}
```

This implementation satisfies every listed postcondition for every allowed input. It never over-reserves and never returns a negative number. But it is useless for the intended business purpose.

For an available quantity of 10 and a requested quantity of 7:

| Implementation | Result | Weakened contract | Intended behavior |
| --- | ---: | --- | --- |
| Reserve the minimum | 7 | Satisfied | Correct |
| Always return zero | 0 | Satisfied | Incorrect |

The flaw is **underspecification**: the contract allows behaviors that the business does not intend to permit. The original, stronger postcondition excludes those behaviors.

There is a related risk of vacuous proofs: a precondition that cannot be satisfied, for instance, makes a guarantee about calls satisfying it meaningless for actual execution.

This is not just a hypothetical concern. The 2024 paper [Testing Specifications in Dafny](https://popl24.sigplan.org/details/dafny-2024-papers/6/Testing-Specifications-In-Dafny) describes IronSpec, which applies specification mutation and spec-testing proofs to expose weaknesses in contracts. The researchers reported finding specification defects in three open-source verified systems.

The central lesson is that mathematically verified code is not necessarily correctly specified code. We still need to validate the specification against stakeholder intent, including what should happen in edge cases and what must never happen. Testing expectations, reviewing the contract and exploring unwanted behaviors remain valuable.

## What AI agents change

Historically, formal verification has often been expensive in engineering effort. Beyond normal programming, teams need to formalize requirements, describe assumptions, develop proof annotations and maintain these artifacts as code evolves.

Agents may help reduce that cost by:

- Translating agreed requirements into candidate formal contracts.
- Generating implementations against those contracts.
- Suggesting invariants, lemmas and proof hints.
- Iterating on feedback from a verifier.
- Explaining failed obligations and exploring possible counterexamples.

A useful division of responsibility is:

```text
Human intent and acceptance criteria
                |
        Reviewed formal contract
                |
         AI-generated implementation
         and proof annotations
                |
          Independent verifier
                |
     Checked evidence for stated properties
```

The agent can make unsuccessful proof attempts. Its reasoning does not have to be trusted if a sound independent checker rejects invalid proofs and the validation process protects the contract and its assumptions.

Compare this with having one LLM write code and another LLM review it. An independent AI reviewer can be valuable, but its approval is not itself a mathematical proof. A verifier supplies a fundamentally different kind of feedback. The agent's confidence is irrelevant to whether a valid proof exists.

### Evidence from recent research

The September 2025 preprint [A benchmark for vericoding: formally verified program synthesis](https://arxiv.org/html/2509.22908v1) uses the term *vericoding* for LLM-assisted generation of formally verified programs from formal specifications. The authors collected 12,504 formal specifications and reported the following headline results for their experimental setup:

| Verification environment | Reported success |
| --- | ---: |
| Dafny | 82.2% |
| Verus / Rust | 44.2% |
| Lean | 26.8% |

These results are for the experiments described in that preprint, not a current ranking of the tools or an estimate of success on production applications. Differences in task sets, specification quality, language semantics, proof strategies and model capabilities affect the comparison.

A particularly relevant finding is that manual inspection of a sample of successful outputs identified weak specifications (about 9%) and poor specification translations (about 15%). Those outputs could satisfy the formal task while failing to represent the original intended problem.

Another study, [Dafny as Verification-Aware Intermediate Language for Code Generation](https://arxiv.org/html/2501.06283v1) (January 2025), explored using Dafny as an internal representation before compiling verified programs to a mainstream language. The authors evaluated a prototype on HumanEval Python tasks and described problems with generated-code readability, interoperability and maintaining guarantees through subsequent transformations. In particular, LLM-based readability changes were not verified for semantic equivalence in the prototype.

Together, these studies demonstrate promising capabilities in defined experimental settings. They do not establish that agents can reliably generate fully verified enterprise applications, or that verification is economically justified for every task.

## Different verification targets and techniques

The term formal verification covers more than one approach. The following is an orientation, not a complete tool comparison.

| Approach | What is examined | Representative tools or projects |
| --- | --- | --- |
| Deductive program verification | Code against contracts and logical properties | Dafny, Verus |
| Model checking | Reachable behaviors of a formal system model | TLA+ with TLC |
| Interactive theorem proving | Formal statements and proofs checked by a proof assistant | Lean |
| Verified compilation | Preservation of program behavior through compilation | CompCert, Rattle's verified backend |

These categories overlap. Tools can combine techniques, and their precise guarantees depend on what was modeled and actually checked.

One especially important distinction is between verifying a system design and verifying its executable implementation.

In [How Amazon Web Services Uses Formal Methods](https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods) (2015), AWS engineers described using TLA+ to detect subtle problems in distributed system designs. They also explicitly acknowledged that verifying a design did not establish that the production implementation faithfully implemented it.

This distinction is significant for an existing Symfony or Nuxt application. An agent could create a formal model of an inventory reservation protocol, including concurrent requests and failures, and use model checking to find a counterexample. That is valuable even if the PHP implementation has not been formally verified. However, the model result must not be presented as a proof of the actual PHP service.

Likewise, deductive verification of the small Reserve function does not establish that a database-backed reservation workflow is safe from races. Two processes might read the same available quantity and commit incompatible changes. The pure function's contract can be true while the overall transaction protocol is incorrect.

## Applying formal verification in existing applications

A team does not need to replace its entire stack to benefit from formal reasoning. Choose a property worth establishing and decide which verification target is appropriate.

| Area | Candidate property or model |
| --- | --- |
| Symfony authorization | Allowed operations preserve tenant isolation. |
| Background jobs | Retried operations do not cause duplicate business effects. |
| State machines | Forbidden transitions are unreachable. |
| Shared SDK and frontend | Data transformations preserve agreed invariants. |
| Unit conversion | Conversions preserve explicitly defined numerical relationships within accepted rounding and representation rules. |
| Concurrent workflows | Interleaved updates cannot break a shared-state invariant. |

These are candidate applications, not claims about existing code. Each one needs a well-defined scope, semantics and assumptions before it can be verified.

There are several levels of adoption:

1. Make critical business invariants and contracts explicit; validate them with normal engineering checks.
2. Formally model a difficult protocol or state machine to search for design flaws.
3. Isolate a critical algorithm and consider implementing it in a verification-aware environment.
4. Where needed, establish the connection between the verified artifact and deployed code, including compilation, integration and external assumptions.

Do not mistake these levels for a mandatory maturity ladder. A simple database constraint, transaction design or property-based test may be the most appropriate solution.

A Markdown functional specification, AGENTS.md, OpenAPI definition and TypeScript interfaces can all help steer agents. They may also contain mechanically checkable constraints. But they are not, merely by their existence, formal proofs that executable code satisfies business requirements.

Similarly, if an agent translates a verified Dafny algorithm back into PHP or TypeScript by hand, the original proof does not automatically transfer to the translated code. The relationship between the artifacts needs its own justification.

## Agent instructions and acceptance evidence

A practical first step is to ask the agent to analyze an important property and select an appropriate verification method before implementing it.

For example, the following is an illustrative instruction for Codex or Claude Code:

```text
Identify the intended behavior and the critical invariant
of this operation. State the valid inputs, environmental
assumptions, success conditions and forbidden behaviors.

Propose a contract independently of the implementation.
Identify trivial or undesirable implementations that would
satisfy that contract. Flag ambiguities for human review.

If formal verification is practical, propose a small
verification target and explain exactly what the result
would establish. Otherwise recommend a simpler check.
```

For a repository that actually uses a verifier, a project-level instruction could establish boundaries:

```markdown
## Verification rules

- Treat approved contracts and verification assumptions as
  requirements, not obstacles to making verification pass.
- Do not weaken postconditions, narrow supported inputs, add
  unsupported assumptions or disable checks to resolve a
  failed proof without explicit approval.
- Verify the relevant implementation and record which proofs
  succeeded, failed or remain incomplete.
- Identify any unverified dependencies, translations or
  integration boundaries.
- Keep acceptance and integration tests for properties outside
  the formal model.
```

These are proposed engineering practices, not built-in instructions of either agent.

For review, ask for the actual verification artifact and result, the agreed specification, the property proved and the assumptions that limit it. Where an automated check is available, execute it independently in CI rather than trusting an agent's narrated success. Protect the verifier configuration and the contract against silent weakening.

This connects to quality gates, verification debt, independent agent review and spec-anchored development: an assurance claim only has value when its evidence references the right artifact and the right requirement.

## Where Anthropic Rattle fits

[Anthropic Rattle](https://github.com/anthropics/rattle/) is a research language inspired by Rust, built around contracts and formal program logic. Anthropic states that a motivating goal is enabling increasingly capable models to assist with proving the correctness of larger and more complex programs.

The repository includes:

- Rattle itself, with its compiler, program logic and examples.
- AnTT, a dependent type theory and proof assistant used for contracts and proofs.
- Formal models of x86 processors and Linux processes.

Its notable ambition is carrying functional correctness and other guarantees towards the executable machine code rather than stopping at the level of source syntax. Its verified backend reasons about the compiler's intermediate representation (MIR) and the target model.

This does not mean every component and environmental assumption is verified. The project's [Rattle documentation](https://github.com/anthropics/rattle/blob/main/rattle/README.md) and [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) clarify that the source-to-MIR translation is trusted for correctness, that parts of the toolchain remain trusted, and that the formal machine and OS models are not proved equivalent to real systems. Resource exhaustion and other explicitly excluded behaviors also limit the guarantee.

At the time of the source check, Rattle was described as a research preview, not maintained or accepting contributions, with known gaps and an explicit warning against production use. Treat it as a research direction, not a recommendation to deploy it.

The problem of preserving verified behavior across compilation predates Rattle. [CompCert](https://compcert.org/motivations.html) is an established example of a compiler with a machine-checked semantic preservation theorem whose exact boundaries must also be understood.

## Trust boundaries and limitations

Formal verification shifts trust rather than eliminating it.

A claim of verified correctness should identify:

- The specification: did we formalize the right requirements?
- The scope: which properties and inputs are covered?
- The semantic model: does it represent the actual execution environment adequately?
- The trusted assumptions: which components, contracts or external behaviors are accepted without a proof?
- The verifier and build chain: what must be trusted for the result to be valid?
- The deployed artifact: is it the same artifact that was verified, or is a verified transformation connecting them?

A useful real-world illustration is [seL4's explanation of what its proofs assume](https://www.sel4.org/Verification/assumptions.html). Even a highly verified operating system kernel has explicit assumptions concerning hardware, some low-level code, initialization and other environmental behavior.

Avoid common mistakes:

- Assuming verification covers every business requirement just because a tool reports success.
- Confusing a proof about a model with a proof about the implementation.
- Weakening a contract or adding unjustified assumptions to satisfy a difficult proof obligation.
- Treating a solver timeout as evidence of incorrect code.
- Ignoring termination, resource exhaustion, concurrency, numeric overflow or integration boundaries when those matter to the property.
- Removing ordinary tests, runtime safeguards or monitoring simply because a component has been formally verified.

## When formal verification is excessive

Formal verification brings costs in formalization, specialist knowledge, toolchain maintenance, proof construction and future changes. Agent assistance may reduce some costs, but it does not eliminate the need to validate requirements and understand what is proved.

For a routine CRUD endpoint, presentation component or low-risk change, ordinary tests, static analysis, code review and existing application constraints are often sufficient. A database uniqueness constraint may be a simpler and more effective way of enforcing a local data invariant than introducing a formal proof language.

A stronger case exists when a narrow, important property is difficult to establish by conventional testing, the consequences of failure are substantial, and the property can be formalized and maintained at reasonable cost.

The appropriate choice depends on what evidence is missing, not how advanced the verification technique sounds.

| Method | Primary kind of evidence |
| --- | --- |
| Unit and integration testing | Observed behavior on selected scenarios |
| Property-based testing | Behavior over generated input samples |
| Static analysis | Findings or guarantees within supported program analyses |
| Formal verification | Logical guarantees for explicitly defined properties within a model |
| Acceptance testing | Evidence that stakeholder expectations are met |
| Observability | Evidence of actual behavior in a running system |

Some static analyses are themselves formal methods. These categories describe practical roles, not strict disjoint academic definitions.

## The central engineering lesson

We do not necessarily need to trust an AI agent's internal reasoning to trust a formally checked proof it produces. We need reliable verification of the correct property, against the correct artifact, under acceptable assumptions.

The human responsibility moves towards deciding what correctness means, reviewing contracts, controlling trust boundaries and choosing how much assurance a change requires. The agent can help with formalization and the mechanics of implementation and proof construction, but responsibility for accepting evidence remains with the engineer.

Formal verification is therefore not a replacement for software engineering judgment. It is another, potentially much stronger, source of evidence in an AI-assisted delivery process.

## Sources and further reading

Sources inspected during the learning session; evolving documentation and repository status were checked on 2026-12-22. The illustrative Dafny and PHP examples were not executed. The research benchmarks are reported findings, not experiments reproduced in this session.

- C. A. R. Hoare, [An Axiomatic Basis for Computer Programming](https://sites.cs.ucsb.edu/~kemm/courses/cs266/acmhoare69.pdf), Communications of the ACM, October 1969.
- Dafny, [Getting Started with Dafny: A Guide](https://dafny.org/latest/OnlineTutorial/guide), documentation using Dafny 4 syntax.
- Dafny, [Verification Optimization](https://dafny.org/latest/VerificationOptimization/VerificationOptimization), official documentation on verification goals, SMT solving and proof performance.
- Eli Goldweber et al., [Testing Specifications in Dafny](https://popl24.sigplan.org/details/dafny-2024-papers/6/Testing-Specifications-In-Dafny), Dafny workshop at POPL, January 2024.
- Sergiu Bursuc et al., [A benchmark for vericoding: formally verified program synthesis](https://arxiv.org/html/2509.22908v1), arXiv preprint v1, September 26, 2025.
- Yue Chen Li, Stefan Zetzsche and Siva Somayyajula, [Dafny as Verification-Aware Intermediate Language for Code Generation](https://arxiv.org/html/2501.06283v1), January 10, 2025.
- Chris Newcombe et al., [How Amazon Web Services Uses Formal Methods](https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods), Communications of the ACM, 2015. [Full paper](https://www.cl.cam.ac.uk/teaching/2021/HLog%2BModC/How-Amazon-Web-Services-Uses-Formal-Methods.pdf).
- Anthropic, [Rattle](https://github.com/anthropics/rattle/), [language documentation](https://github.com/anthropics/rattle/blob/main/rattle/README.md), and [Threat Model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md).
- CompCert, [Context and motivations](https://compcert.org/motivations.html), official explanation of verified compilation and semantic preservation.
- seL4, [What the Proofs Assume](https://www.sel4.org/Verification/assumptions.html), official description of environmental and trusted-code assumptions.
