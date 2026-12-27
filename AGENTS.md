# AGENTS.md

UIDF (User Interface Description Format) is an open format for describing user
interfaces, including their structure, appearance, behavior, motion and
accessibility. It is an Open Tech Foundation project.

## Rules

* AI agents recommend; a human decides. Do not build on a **Proposed** decision or an open question in `docs/DECISIONS.md`.
* Read `docs/DECISIONS.md` before related work. Never silently override an accepted decision; recommend the change and wait for approval.
* Record every approved decision with its reason and the alternatives rejected.
* If requirements are ambiguous, ask instead of assuming.
* **Never** run `git push`, open or merge a pull request, or publish a release. A human does these.
* **Never** add a `Co-Authored-By` trailer or any other AI attribution to commit messages or PR bodies.

## Project rules

* UIDF stores a design. Rendering, previewing, editing and code generation belong to consumers.
* The specification must still define what every property means, so that consumers agree.
* A UIDF file is data. It never contains executable code.
* Reuse an existing standard where one fits.
* Write the specification in our own words. Do not copy text from other formats' specifications.
* OTF does not certify or verify implementations. Do not add certification wording.

## Documentation

| File | Holds |
|---|---|
| `docs/SPEC.md` | **What** the format is |
| `docs/DECISIONS.md` | Each decision, why, what was rejected, and open questions |
