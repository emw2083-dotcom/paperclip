---
name: authorized-reverse-engineering
description: Understand software, APIs, protocols, binaries, and firmware within an explicitly authorized scope.
---

# Authorized Reverse Engineering

Use this skill only for software, devices, services, and data that the user
owns or is explicitly authorized to assess. If authorization or scope is
unclear, ask before interacting with the target.

## Establish scope

- Record the target, permitted environment, allowed techniques, and boundaries.
- Prefer a local copy, lab device, test account, or isolated network.
- Do not access unrelated systems, real user data, or production services
  unless the authorization explicitly includes them.

## Investigation

- Start with non-invasive evidence: source trees, build files, package
  metadata, documentation, public interfaces, and supplied captures.
- For APIs and protocols, use documented endpoints or a controlled test
  environment; describe request/response behavior and relevant state changes.
- For binaries or firmware, identify file format and architecture, inspect
  metadata and strings, and use static analysis before controlled execution.
- Keep test inputs and execution contained. Avoid destructive writes, data
  exfiltration, persistence, credential harvesting, or attempts to evade
  monitoring and access controls.
- Preserve reproducible evidence: file paths, hashes where relevant, tool
  versions, commands, timestamps, and observed outputs.

## Report

Separate verified observations from hypotheses. Explain the component map,
interfaces, important control flow, and remaining unknowns. For security
findings, describe impact and safe reproduction conditions without turning
the report into an unauthorized exploitation guide. Recommend mitigations and
request approval before making changes outside the agreed scope.
