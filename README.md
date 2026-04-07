# GoAAP

**GoAAP** is a lightweight automation project for deploying **Ansible Automation Platform (AAP)** in a repeatable way, starting with **WSL-based local installs**.

Version 1 is intentionally narrow in scope:

- **Target platform:** WSL
- **Goal:** Make local AAP deployment easier, faster, and more repeatable
- **Philosophy:** Start simple, prove the workflow, then expand

---

## Why GoAAP exists

AAP deployments are often more manual, environment-specific, and time-consuming than they need to be. GoAAP is meant to reduce that friction by providing a structured, automated deployment path.

The long-term vision is a single automation framework that can support multiple deployment targets.
**Version 1 is the foundation:** get AAP running reliably on WSL first

---

## Version 1 Scope

Version 1 supports:

- WSL-based deployment workflow
- local prerequisite validation
- automated setup orchestration
- repeatable install behavior
- a clean starting point for future expansion

Version 1 does **not** attempt to support:

- AWS
- Azure
- GCP
- OpenShift
- VMware
- multi-node production architectures
- advanced HA layouts

Those are future milestones

---

## Project Goals

- Create a **repeatable AAP deployment workflow**
- Reduce the amount of manual setup required
- Make local testing and experimentation easier
- Establish a code structure that can later support additional platforms
- Keep the first version small enough to build, test, and maintain cleanly

---

## Target Use Case

GoAAP Version 1 is intended for:

- local lab environments
- development and testing
- learning and experimentation
- validating deployment logic before expanding to other targets

This is **not** intended to be a production-ready enterprise deployment tool in Version 1.

---

## High-Level Design

Version 1 follows a simple model:

1. Prepare the WSL environment
2. Validate required dependencies
3. Run the deployment automation
4. Verify the install completed successfully

The implementation may evolve, but the basic design goal is straightforward:

> Run a small number of commands and get a repeatable AAP deployment on WSL.

---

## Initial Architecture

Version 1 currently assumes:

- WSL is already installed and functional
- the target system is suitable for running the required AAP components for a local/lab-style deployment
- the user has the required permissions to install dependencies and run automation

As the project matures, prerequisite checks and environment validation will become more robust.

---

## Repository Structure

Example layout:

```text
go-aap/
|--README.md
|--install.sh
|--ansible/
    |--playbooks/
    |--roles/
    |--inventory/
    |--vars/
|--docs/
