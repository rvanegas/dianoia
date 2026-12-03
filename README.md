# Dianoia — An Argument Clinic

**Multi-agent argument formalization and evaluation service**
Python · FastAPI · Anthropic API

[dianoia.twohands.co](https://dianoia.twohands.co/docs) (the API reference)

---

## What it is

Dianoia is a backend service for extracting, formalizing and evaluating
arguments in free-form text. Given argumentative prose, it returns a
structured sequence of propositions and the inferences between them. Each
step is assessed on whether its premises are likely to be true, whether it
would follow if they were (content validity), and whether its logical form
alone supports it (formal validity). It also returns structural findings and
revisions that would strengthen the argument.

Dianoia has no interface of its own. It is the analytical engine behind
[noesis](https://github.com/rvanegas/noesis), which extracts arguments from a
person's library through it, and [Roxana](https://github.com/rvanegas/roxana),
whose discussions it analyzes.

---

## Why it exists

Most argument analysis tools either stay at the level of informal critique or
require users to formalize arguments by hand before evaluation. Dianoia
automates the formalization while keeping content validity ("would this
follow if the premises were true?") apart from formal validity ("does the
logical form itself support the inference?"). That distinction turns out to
matter a great deal when working with language models.

---

## Architecture

**Agents**: specialized agents run on worker threads, one per agent type,
each waiting on a condition variable for work and never polling. Each agent
receives only the fields its task needs. The content evaluators never see
the formalization, and the form evaluator never sees the natural-language
text.

- **Truth evaluator**: how likely each proposition is to be true, and why
- **Content-validity evaluator**: whether each step follows, given its justifiers
- **Formalizer**: the logical form of each proposition, as a structured AST
- **Form evaluator**: validity at the level of logical form alone
- **Phrasing evaluator**: whether each proposition is phrased so it can be formalized
- **Improver**: revisions to weak or invalid steps

**Evaluators diagnose, the improver prescribes.** The evaluators emit only
scores and diagnoses. The improver is the sole source of recommendations,
and every recommendation is applyable: a structured addition or rewrite of a
proposition, synthesized across all the evaluators' findings, which Roxana
can apply in one step.

**A deterministic auditor** checks structural conditions that need no model,
such as a step cited as its own justifier.

**Snapshots**: every result is bound to the snapshot of the argument that
triggered it, so a re-run replaces its predecessor and nothing stale or
interleaved is ever shown. Results are held in memory with a three-day TTL
and polled by the client.

**Extraction with stances**: noesis's `extract` route takes a document and,
optionally, the participants of a conversation. It returns the argument with
who accepts and who rejects each step and each inference, while the
propositions themselves state content and never name who holds them.

**Normalization**: a two-pass normalizer replaces the model's semantic names
(`is_mortal`, `socrates`) with canonical symbols: predicates as `P Q R`,
constants as `a b c`, bound variables per formula. The printed form is
always regenerated from the normalized tree, never taken from model output.

**The contract**: the agents' results are typed as a discriminated union and
published in `/openapi.json`. Roxana generates its types from it, and a test
holds the models against a recorded real response.

**Callers and hosting**: every `/api` route requires a caller, either
noesis's service token or a person's access token from
[dianoia-auth](https://github.com/rvanegas/dianoia-auth). A person's token is
an EdDSA JWT, checked against auth's published keys, with no call to auth on
the request path. CORS admits only Roxana's origins. The service runs in
Docker on the `commons` box behind Caddy, and `ts deploy` runs the whole test
suite before it ships.

---

## The logic layer

The formal representation is a modal first-order logic with identity and
predicate variables, implemented as immutable Python dataclasses. The type
hierarchy covers:

- Variables, constants and predicate variables
- Predicates and identity
- Quantifiers (universal, existential), including over predicates
- Modal operators (necessity, possibility)
- Connectives (conjunction, disjunction, negation, implication, biconditional)

Each formula serializes to JSON and to an ASCII notation (`LOGIC-JSON.md`,
`LOGIC-ASCII.md`). This is not a wrapper around an existing logic library. It
is a ground-up implementation for formalizing natural-language arguments.

---

## A research finding

Building and running Dianoia produced an empirical result worth noting:

Language models can extract logical form correctly. They can evaluate formal validity correctly when presented with pure logical form. But when asked to perform both operations together — evaluating validity of a formalized argument while the original natural language content is still present — performance degrades significantly, even with explicit instructions to focus on form.

The fix: a two-context architecture that extracts form in one agent call and evaluates in a separate call with the content removed. This works reliably.

The implication: semantic and formal processing in current language models are architecturally entangled rather than modular. The model cannot cleanly suppress content-driven associations when performing formal operations, even when instructed to. Architectural separation compensates where instructional separation fails.

That leaves the formalization to the model, and a question the project is
now working on: whether a model sees the form in the content, or only
associates the one with the other. It can be tested by holding an argument's
form fixed while its content varies ([the back story](https://twohands.co/story/#association)).

---

## Name

In Platonic epistemology, *dianoia* is discursive reasoning: working through
an argument step by step from starting points taken as given. That is what
the service does. *Noesis* is direct understanding, the grasp of the whole,
and gives its name to the library from which Dianoia's arguments are drawn.

---

## Related projects

- [noesis](https://github.com/rvanegas/noesis): a person's libraries, from which arguments are extracted through Dianoia
- [Roxana](https://github.com/rvanegas/roxana): public dialectic, whose discussions Dianoia analyzes
- [dianoia-auth](https://github.com/rvanegas/dianoia-auth): the one sign-in, whose tokens Dianoia accepts
