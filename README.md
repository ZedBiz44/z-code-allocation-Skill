# Code Allocation

This repository is the technical source of truth for `z-code-allocation`, the authoritative workflow for looking up, reserving, confirming, failing, or checking record codes through the configured central allocator.

## Maintained Notion SOP

- [Z-Code-Allocation-Skill-SOP](https://app.notion.com/p/3a3a3e33d58180f7bf5ed69f0a398b84)

Notion maintains the operating SOP; this repository maintains the skill files and supporting resources. Read the complete current skill folder, including the references required by the task. GitHub publication does not prove installation or a live runtime test.


## When to Use This Skill

- A governed record needs an authoritative code before it can be created or published.
- An allocated code must be confirmed, released, or marked failed through the central service.
- A worker must verify the status of a code instead of guessing or reusing an identifier.

## When Not to Use It

Do not use this skill to invent codes, bypass review, or retry an uncertain publication by creating another page.

- Invent, reuse, or locally generate a code when the central allocator is available.
- Use the skill for general naming conventions that do not require a tracked record code.
- Continue a record-creation workflow after an allocation error without resolving the authoritative state.

## Authoritative Source and Repository Contents

`SKILL.md` is the authoritative runtime guide. The repository root is the authoritative technical source, while operational SOPs or governed business records remain in their approved operational systems.

- `SKILL.md` is the authoritative runtime guide and defines the skill contract.
- `agents/openai.yaml` provides runtime discovery metadata for supported OpenAI-compatible environments.
- `docs/` records implementation, pilot, validation, deployment, or operational context where applicable.
- `scripts/` contains deterministic validation and, where required, package-build helpers.

## Validation and Deployment

Run the repository validation before release or installation. Build a deployable package only when the target runtime or approved rollout requires one.

```bash
python3 scripts/validate_skill.py .
python3 scripts/test_client_semantics.py
python3 scripts/build_package.py
python3 scripts/validate_skill.py dist/z-code-allocation
```

The client semantic test verifies that a normal lookup miss returns `found: false` with exit code `0`, while authentication, unknown-status, malformed-command, transport, and server failures remain nonzero. It tests both bundled clients without using production credentials or allocating a code.

Validate on the actual target runtime after installation. Do not assume discovery paths, credentials, or platform behaviour without checking the live environment.

## Safety and Approval Boundaries

Never expose secrets. Fleet installation requires Jack's approval after a successful one-agent pilot. This catalogue-enabled release is a candidate until that pilot; it requires the updated allocator.

Treat allocator responses as the source of truth. Preserve reservation and failure records, do not expose credentials, and stop for clarification when the configured allocator or record type is ambiguous.

## Status and Contributions

Keep this README aligned with the actual skill contract and file structure. Make changes through version control, validate them before release, and document material deployment or governance decisions in the repository’s approved records.

## Record administration client contract

The Node and Python helpers expose rename-record, delete-record and the existing rename-lane API. These require an administrator identity and explicit flags; no command invents codes or silently edits registry fields. Rename requests include the exact original Notion URL, saved Page-Name and reason. Delete requests include the exact original URL and reason; deletion_pending requires mirror verification. The server requires the original already in Notion Trash. Completed deletion leaves no old-code alias or tombstone. Maintained operating instructions remain in Notion.
