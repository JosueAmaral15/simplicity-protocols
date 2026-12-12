# Proposed SP3 extension: multi-agent task ownership

Date: 2026-12-12. Status: proposal for maintainer review, not normative until adopted. Based on Chat Insight AI coordination requirements and SP3 v4.5 (English source blob f1a1b2dc4dfddec06c0c3db8a7470e5fe2e9c4e5).

## Integration with SP3
The Golden Rules require one task at a time; Ordinal Task Organization permits parallel independent tasks and requires serialization of dependent tasks. Interpret these together: one active implementing agent per task, one active task per agent. Sibling or cousin tasks are candidates for parallelism, not proof of independence. Check actual dependencies, shared resources and affected paths. Preserve MoSCoW, complexity, issue IDs and ordinal prefixes. Use stable task IDs independent of ordinal ordering.

## Proposed mandatory rules for multi-agent projects
1. Read the full chosen protocol and project documentation, code, history and tests before implementation.
2. Refresh docs/TASKS.md and the authoritative ownership registry. Select one eligible task, check dependencies and conflicts, use a unique COM-UUID implementation branch and confirm exclusive reservation remotely before changing code.
3. Do not duplicate work, reserve multiple tasks, overwrite another agent's work or infer abandonment from inactivity.
4. Record task ID, unique agent/session ID, branch, UTC timestamps, dependencies, affected paths, blockers, progress, verification and PR. Do not store credentials or private user data.
5. States: PENDING, RESERVED, IN_PROGRESS, TESTING, IN_REVIEW, COMPLETED; BLOCKED retains ownership. Completion requires acceptance criteria, verification and integration. Explicit authorized release or handover is required.
6. Refresh before every transition; use atomic or conflict-detecting writes. On conflict reread and revalidate. Never force-push.
7. Until coordination is verified, use explicit maintainer assignment and serialize conflicting work.

## Reference implementation (optional)
A GitHub project may use docs/TASK-REGISTRY.json on a dedicated task-coordination branch, only with explicit maintainer approval of the exception to COM-UUID naming. Implementation branches retain SP3 naming. Use a single authoritative registry, expected blob SHA updates, full validation of proposed changes, and remote confirmation. This is cooperative coordination, not an access-control boundary. Other platforms may use transactional storage or equivalent locking. Keep TASKS.md as backlog and history-chat.md as conversation record. AGENTS.md may be an explicitly approved root entry point pointing to docs/ instructions.

## Acceptance tests
Test simultaneous claims of the same task (exactly one succeeds), duplicate owner, unmet dependencies, overlapping paths, stale revisions, blocked ownership, authorized handover, and completion after integration. If CI is unavailable, run equivalent local tests and preserve evidence; never report unexecuted tests as passing. If no execution environment exists, keep automated coordination inactive.

## Adoption and rollback
Review both English and Portuguese protocol editions before normative integration. Update relevant branch rules, ordinal task organization, task templates, status legend and table of contents consistently. Do not silently replace existing rules. Rollback: disable automated claims, preserve ownership history and return to explicit maintainer assignments. No production data affected.

## Study limitation
This proposal is grounded in the inspected SP3 Golden Rules, branch procedure and ordinal organization sections. Full 100% protocol reading and cross-reference investigation are not yet certified.
