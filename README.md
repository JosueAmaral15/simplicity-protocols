# 📚 Simplicity Protocols

**Collection of Software Development Methodologies**
> *Standardization, Quality, and Efficiency for Different Contexts.*

This repository contains the "Simplicity" suite, a set of protocols created by **Josué Amaral** to guide the software development lifecycle, from rapid prototyping to critical production systems.

The protocols guide developers and AI assistants through planning, implementation, testing, documentation, debugging, security, and continuous improvement.

## 🚦 Which Protocol Should I Use?

| Protocol                                        | Best For                            | Focus                             |
| ----------------------------------------------- | ----------------------------------- | --------------------------------- |
| 📘 **[Simplicity 1](SIMPLICITY_PROTOCOL_1.md)** | Prototypes, studies, internal tools | Speed and fundamentals            |
| 📕 **[Simplicity 2](SIMPLICITY_PROTOCOL_2.md)** | Teams and enterprise projects       | Governance, reviews and scale     |
| 📗 **[Simplicity 3](SIMPLICITY_PROTOCOL_3.md)** | Solo production projects            | Security, robustness and autonomy |

### 📘 Simplicity 1

Lightweight methodology with the essential development cycle:

**Read → Plan → Code → Test → Document**

Best for learning, prototypes and non-critical projects.

### 📕 Simplicity 2

Designed for teams and enterprise environments.

Includes:

* Peer code review
* ADRs
* QA and governance
* Security and compliance
* Sprint retrospectives

### 📗 Simplicity 3

Designed for a **solo developer running production software**.

It replaces team bureaucracy with automation and technical rigor:

* OWASP security
* CI/CD
* Rollback plans
* Profiling
* Decision matrices
* Automated validation

> **Philosophy:** Automate what a team would normally do.

---

## 🤖 AI Assistants

The protocols are designed to work with AI development assistants such as Cursor, GitHub Copilot and similar tools.

### Core Rule

> 📖 **Read and understand the selected protocol and project documentation before implementing changes.**

Before coding, the AI should understand:

1. The selected Simplicity Protocol
2. Existing project documentation
3. `TASKS.md`
4. Architecture and requirements
5. Relevant code and tests

---

## ⚠️ Error-First Rule

Existing workspace errors have priority over new features.

AI assistants should resolve relevant:

* Syntax errors
* Build failures
* Test failures
* Missing files
* Code inconsistencies
* Critical ambiguities

before continuing implementation.

---

## 📚 Documentation

Documentation is part of the implementation, not an optional final step.

Recommended structure:

```text
README.md
TASKS.md
history-chat.md

docs/
├── REQUIREMENTS.md
├── ARCHITECTURE.md
├── CHANGELOG.md
├── vX.Y.Z-SPECIFICATIONS.md
└── plans/
```

Depending on the selected protocol, additional directories may include:

```text
docs/ADR/
docs/security/
docs/rollback/
docs/api/
```

---

## 📋 Task Management

`TASKS.md` is the central project task list.

Tasks can be classified by:

**Status**

* 🔴 Not Started
* 🟡 In Progress
* 🟢 Done
* 🔵 Blocked

**Priority**

* 🔴 Must Have
* 🟡 Should Have
* 🟢 Could Have
* ⚪ Won't Have

Complex tasks can receive detailed action plans under:

```text
docs/plans/
```

---

## 🔍 Debugging

The protocols encourage systematic debugging.

### Binary Search

When the failure region is large, divide the search space repeatedly instead of checking everything linearly.

Applicable to:

* Code regions
* Dependencies
* Configurations
* Datasets
* Features
* Git history

For Git regressions, use:

```bash
git bisect
```

### Associative Memory

AI assistants should learn from recurring error patterns by associating:

**symptom → cause → solution**

This improves future debugging and reduces repeated mistakes.

---

## 🌳 Tree Imports Analogy

The **[Tree Imports Analogy](TREE_IMPORTS_ANALOGY.md)** models software architecture as a tree:

```text
Root
├── Branch
│   ├── Leaf
│   └── Leaf
└── Branch
```

* **Root:** orchestrator
* **Branches:** coordinators
* **Leaves:** specialized executors

> The root should orchestrate, not perform all the work.

---

## 🌐 Technology Selection

For new projects, technology should be evaluated **before implementation**.

Consider:

* Project requirements
* Maintainability
* Security
* Ecosystem maturity
* Deployment
* Long-term support
* Team or solo-development context

For established projects, preserve the existing stack unless there is a justified reason to migrate.

---

## 🔐 Security

Secrets must never be committed to Git.

Examples:

```text
API keys
Passwords
Access tokens
Private keys
Database credentials
JWT secrets
```

Use environment variables or dedicated secret-management systems instead.

---

## 🔀 Multi-AI Development

When multiple AI assistants work on the same project, coordination should prevent conflicting modifications.

Supported approaches include:

1. Shared filesystem state
2. External orchestrator
3. tmux + local controller

Detailed implementations are documented inside the protocols.

---

## 💻 Code Quality

Code should contain useful comments when they explain:

* Why a decision was made
* Non-obvious behavior
* Edge cases
* Architectural choices
* Important TODOs

Avoid comments that merely repeat the code.

---

## 📮 Feedback

Feedback can be managed through:

* GitHub Issues
* GitHub Discussions
* Private contact channels for sensitive matters

---

## 📖 Additional Documentation

* 📘 [Simplicity Protocol 1](SIMPLICITY_PROTOCOL_1.md)
* 📕 [Simplicity Protocol 2](SIMPLICITY_PROTOCOL_2.md)
* 📗 [Simplicity Protocol 3](SIMPLICITY_PROTOCOL_3.md)
* 🌳 [Tree Imports Analogy](TREE_IMPORTS_ANALOGY.md)
* 📊 [Ordinal Task Organization](ORDINAL_TASK_ORGANIZATION.md)

---

## 📝 Credits

**Author:** Josué Amaral

**Purpose:** Standardization, quality, security and efficiency in software development.

> *"I want complete and professional work!"*

