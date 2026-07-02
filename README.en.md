# Bad Guy

[中文](README.md) | [English](README.en.md)

Bad Guy is a structured cybersecurity capability knowledge base for security research, authorized testing, code auditing, cloud security assessment, incident response, and AI Agent-assisted security workflows.

It is not designed to be just another scanner or exploit tool. Instead, it organizes scattered security methodologies, tool workflows, payloads, dictionaries, vulnerability notes, audit paths, and Agent-readable skills into a local knowledge system that can be searched, reused, and continuously expanded.

In short, Bad Guy solves three problems:

- Security practitioners need clear workflows for deciding what to do in a given task.
- AI Agents need structured skill files to decide when to use which methods and resources.
- Security projects need a unified way to manage dictionaries, payloads, vulnerability references, tool usage, and audit methodologies.

## Positioning

Bad Guy is a security capability orchestration and knowledge-base project. It can be used as:

- A local knowledge base for security teams
- A cybersecurity skill library for AI Agents
- A methodology repository for penetration testing and red-team work
- A workflow reference for code auditing, cloud security, AI security, and incident response
- A unified entry point for dictionaries, payloads, vulnerability notes, and tool playbooks
- A foundation dataset for future MCP services, RAG search, or automated security workflows

The project emphasizes structure and executability. Each capability is represented as an independent `SKILL.md` where possible, each category of testing material has a stable data directory, and vulnerability references are kept in clear categories so both humans and Agents can find and use them.

## What Bad Guy Does

Bad Guy organizes security work into three major resource types.

The first type is skills: `SKILL.md` files. A skill describes how a specific security task should be performed, such as subdomain enumeration, SQL injection testing, Java deserialization auditing, AWS IAM privilege analysis, Kubernetes container escape review, memory forensics, Prompt Injection testing, nuclei scanning, or sqlmap usage.

The second type is data: `Dic/`, `Payload/`, and `Vuln/`. These directories provide materials used during testing and analysis, such as weak-password dictionaries, web path dictionaries, API parameter names, XSS payloads, SSRF payloads, file-read paths, RCE command snippets, upload bypass samples, and product vulnerability notes.

The third type is index and extension resources: `CATALOG.json`, `anthropic-skills/`, and supporting documents. The index helps people and programs quickly understand what the project contains. Extension resources provide broader security skill coverage.

## How It Works

Bad Guy can be understood as a four-layer structure.

### 1. Skill Layer

The skill layer answers: "How should this be done?"

Each `SKILL.md` is a reusable task guide. A typical skill may include:

- Applicable scenarios
- Prerequisites
- Decision logic
- Operating steps
- Recommended tools
- Command examples
- Output format
- Risk notes
- References

For example, when the task is web directory scanning and fingerprinting, use related skills under `recon/` and `tool/`. When auditing PHP file inclusion issues, use audit skills under `code-audit/php/`. When reviewing cloud metadata risks, use the skill under `cloud/cloud-metadata/`.

The value of the skill layer is that it turns experience into workflows, and workflows into searchable files. Neither humans nor Agents need to rebuild the process from scratch every time.

### 2. Data Layer

The data layer answers: "What should be used for testing?"

`Dic/` stores dictionary resources, such as:

- Web directories and sensitive file paths
- Common usernames and passwords
- Port and service brute-force dictionaries
- API parameter names
- HTTP headers
- Middleware paths
- CMS, OA, database, and operations-platform dictionaries

`Payload/` stores testing payloads, such as:

- SQL injection payloads
- XSS payloads
- SSRF payloads
- XXE payloads
- LFI and file-read payloads
- RCE command payloads
- Upload bypass samples
- CORS, HPP, SSI, format-string, and related test cases
- Prompt Injection test materials

`Vuln/` stores vulnerability references, such as:

- Web application vulnerabilities
- Middleware vulnerabilities
- Cloud platform vulnerabilities
- Network device vulnerabilities
- AI application vulnerabilities
- Historical product vulnerabilities and validation notes

The skill layer tells you the testing path. The data layer provides the testing material. Together, Bad Guy does more than say "test for XSS"; it can also provide XSS testing materials and related methodology.

### 3. Index Layer

The index layer answers: "Where are the resources?"

`CATALOG.json` is the machine-readable project index. It records:

- Total number of skills
- Number of dictionary files
- Number of payload files
- Number of vulnerability reference files
- File statistics for each directory
- Paths to all `SKILL.md` files

This file is suitable for scripts, Agents, search systems, or future MCP services. It helps systems locate relevant skills without scanning the entire directory every time.

### 4. Extension Layer

The extension layer answers: "How can more security scenarios be covered?"

`anthropic-skills/` is a separate extension skill corpus. It stores a large set of organized, compressed, and optimized security skills. It is not part of the main categorized skill layout; instead, it acts as a broader supplement for enterprise security, blue-team operations, threat intelligence, detection engineering, compliance frameworks, malware analysis, OT/ICS, cloud governance, vulnerability management, and more.

The main categorized directories focus on curated, practical workflows. `anthropic-skills/` focuses on broader coverage and additional skill material. In practice, start with the main categories first, then search `anthropic-skills/` when the main categories do not cover the task.

## Usage Workflow

### Manual Workflow

1. Identify the task type, such as reconnaissance, code audit, vulnerability validation, cloud security review, incident response, or AI security testing.
2. Enter the corresponding directory, such as `recon/`, `code-audit/`, `cloud/`, `dfir/`, `ai-security/`, or `tool/`.
3. Read the relevant `SKILL.md` and confirm its scenario, prerequisites, and steps.
4. If testing material is needed, use resources from `Dic/`, `Payload/`, or `Vuln/`.
5. Perform the authorized test, audit, or analysis.
6. Organize the result according to the output requirements described in the skill.

### AI Agent Workflow

1. The Agent receives a user task.
2. The Agent matches relevant skills based on task keywords, target type, and security scenario.
3. The Agent reads one or more `SKILL.md` files and forms an execution plan.
4. If dictionaries, payloads, or vulnerability references are required, the Agent reads the data-layer resources.
5. The Agent generates checklists, command templates, audit paths, risk explanations, or report drafts within the authorized scope.
6. Human review is recommended before executing high-risk operations.

### Automation Workflow

1. Read `CATALOG.json` to obtain the project resource inventory.
2. Build a skill search index based on task type.
3. Index `SKILL.md`, `Dic/`, `Payload/`, and `Vuln/` using keyword search or vector search.
4. Use the indexed resources in RAG, MCP, Agent Workflow, or internal platforms.
5. Update the index and resource statistics regularly.

## Directory Structure

| Path | Description |
|---|---|
| `ai-security/` | AI security skills, including Prompt Injection, jailbreaks, prompt leaks, MCP security, Agent security, and AI data security |
| `cloud/` | Cloud security skills for AWS, Azure, GCP, Alibaba Cloud, Tencent Cloud, Huawei Cloud, Kubernetes, Docker, IAM, metadata, CI/CD, and more |
| `code-audit/` | Code audit skills for Java and PHP, covering injection, file handling, authentication, frameworks, deserialization, and exploit chains |
| `ctf/` | CTF skills, including web, reverse engineering, forensics, cryptography, and AI/ML |
| `dfir/` | Digital forensics and incident response skills, including memory, disk, logs, and emergency response |
| `evasion/` | Evasion and adversarial techniques |
| `exploit/` | Exploitation methodologies, including web, auth, network services, binary, and advanced exploitation |
| `general/` | General security workflows, such as report generation, red-team assessment, and local resource usage |
| `hardware/` | Firmware, hardware, and physical security skills |
| `lateral/` | Lateral movement skills, including AD, NTLM, delegation, ACL abuse, ADCS, and persistence |
| `malware/` | Malware analysis skills |
| `mobile/` | Android, iOS, and mobile security skills |
| `postexploit/` | Post-exploitation skills, including privilege escalation, credentials, persistence, tool delivery, and product-specific post-exploitation |
| `recon/` | Reconnaissance skills, including target profiling, passive recon, subdomain enumeration, and JS/API extraction |
| `threat-intel/` | Threat intelligence skills, including IOC, APT, and threat hunting |
| `tool/` | Tool skills, including nuclei, sqlmap, nmap, ffuf, httpx, subfinder, hashcat, impacket, and more |
| `anthropic-skills/` | Extension skill corpus for broader security-task coverage |
| `Dic/` | Dictionary resource library |
| `Payload/` | Payload testing library |
| `Vuln/` | Vulnerability reference library |
| `sources/` | Supporting materials, engineering files, mappings, validation tools, and retained documents |
| `CATALOG.json` | Local machine-readable index |

## About anthropic-skills

`anthropic-skills/` is a separate extension skill collection inside Bad Guy. It is not intended to replace the main categorized skills. Instead, it acts as a broader skill corpus.

This directory is useful for:

- Covering scenarios not yet included in the main categories
- Providing more task expressions for AI Agents
- Building a larger security context for RAG search
- Extracting high-quality workflows and feeding them back into the curated main categories
- Performing skill distillation, summarization, deduplication, and localization

Recommended usage:

1. Start with the categorized skills in the main directory.
2. If the main directory does not cover the task, search `anthropic-skills/`.
3. Extract reusable workflows from `anthropic-skills/`.
4. Move verified, optimized, and deduplicated content back into the main categories.
5. Preserve required license, citation, or source information when publishing or distributing derived content.

This keeps the main directory concise, practical, and high quality while allowing the extension corpus to provide broad coverage.

## Current Inventory

The project currently contains:

- `1008` `SKILL.md` files
- `246` main categorized skills
- `762` extension skills
- `291` dictionary resource files
- `87` payload files
- `648` vulnerability reference files

## Typical Use Cases

### Authorized Penetration Testing

Use `recon/`, `exploit/`, `tool/`, `Dic/`, `Payload/`, and `Vuln/` to organize a complete testing workflow, including reconnaissance, asset discovery, service identification, vulnerability validation, weak-password checks, web testing, and result organization.

### Code Auditing

Use Java and PHP audit skills under `code-audit/` to review injection points, file operations, deserialization, authentication and authorization, framework configuration, frontend risks, and exploit chains.

### Cloud Security Assessment

Use `cloud/` to review IAM, object storage, metadata services, containers, Kubernetes, Serverless, CI/CD, and multi-cloud security risks.

### Incident Response and Forensics

Use `dfir/`, `malware/`, and `threat-intel/` for log analysis, memory forensics, disk forensics, IOC extraction, attack-chain reconstruction, malware analysis, and remediation guidance.

### AI Security Testing

Use `ai-security/` to assess LLM applications, Agent systems, MCP services, prompt management, data leakage, identity abuse, and cross-domain attack chains.

### Tool Workflow Standardization

Use `tool/` to standardize common security-tool workflows and reduce forgotten parameters, ad hoc command usage, and inconsistent output.

## Extending Bad Guy

A recommended skill structure:

```text
category/
  skill-name/
    SKILL.md
    references/
      reference.md
    evals/
      evals.json
```

Recommended `SKILL.md` sections:

- Skill name
- Applicable scenarios
- Non-applicable scenarios
- Prerequisites
- Operating steps
- Tool or command examples
- Input requirements
- Output requirements
- Risk notes
- References

When adding dictionaries, payloads, or vulnerability references:

- Place them under the corresponding `Dic/`, `Payload/`, or `Vuln/` category.
- Prefer lowercase English filenames with hyphens.
- Keep related resources in the same directory to avoid scattered duplicates.
- Add `_meta.yaml` where useful to describe purpose, tags, files, and applicable scenarios.

After updating resources, update `CATALOG.json` so the index matches the actual directory structure.

## Design Principles

- Structured: express capabilities through stable directories and `SKILL.md` files.
- Searchable: make directories, filenames, and indexes easy for both humans and Agents to find.
- Executable: skills should provide practical steps, not only concepts.
- Composable: skills, payloads, dictionaries, and vulnerability references should work together.
- Maintainable: separate extension skills from curated main categories.
- Authorized: all testing capabilities are intended for legal and authorized scenarios.

## Safety and Compliance

Bad Guy is intended only for lawful and authorized security research, internal testing, education, defensive engineering, code auditing, incident response, and security capability building.

The project includes vulnerability validation materials, payloads, dictionaries, tool workflows, and post-exploitation methodologies. Users must ensure they have explicit authorization and comply with applicable laws, rules of engagement, testing scope, time windows, and data protection requirements. Do not use this project for unauthorized attacks, intrusion, data theft, system disruption, or any illegal activity.

## Roadmap

- Add a more complete `CATALOG.json` generation script.
- Add unified frontmatter for main categorized skills.
- Add a local search tool based on keywords and tags.
- Add an MCP service wrapper so Agents can query skills, payloads, and vulnerability references directly.
- Further deduplicate, compress, localize, and feed useful content from `anthropic-skills/` back into the main categories.
- Add more example workflows, such as web penetration testing, Java auditing, cloud security assessment, AI security testing, and incident response.
