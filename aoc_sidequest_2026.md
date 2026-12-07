---
layout: page
title: "TryHackMe: The Unwinnable Game — Writeup"
page_class: walkthrough
permalink: /aoc-sidequest-2026
---

**Room:** [The Unwinnable Game](https://tryhackme.com/room/sq1-the-unwinnable-game-se4d)  
**Difficulty:** Medium  
**Date completed:** 2026-12-07  
**Category:** Web application security

## Overview

This room demonstrates two common security failures: trusting a signing key embedded in client-side JavaScript, and passing user-controlled input to a system shell. The latter can lead to command execution with the privileges of the web application. Operational exploit commands and access payloads are intentionally omitted from this public writeup.

## Recon and enumeration

Service discovery identified a web application running on a Flask development server. Reviewing its static JavaScript revealed that score submissions included an HMAC signature and that the signing key was available in the client bundle.

## Finding 1: Client-side signing key exposure

The application relied on a key delivered to every browser to sign score submissions, then trusted the resulting signature when deciding whether the player had won. Because a client-side secret is not secret, a user could produce valid signatures for scores they had not earned and reach a page intended to be gated behind the game.

**Impact:** The score and win checks could be bypassed, invalidating the game's intended access control.

**Remediation:** Keep signing keys on the server. Enforce game state and score validation server-side, and treat all client-provided values as untrusted. A signature should not be used to prove an event happened when the signing capability is distributed to the client.

## Finding 2: OS command injection

A recovery form accepted a household value and used it as part of a server-side shell operation. Testing in the authorized lab showed that crafted input could cause unintended commands to run under the web application's account.

**Impact:** An attacker able to reach the endpoint could execute commands with the service account's permissions, potentially leading to further compromise depending on the host's configuration.

**Remediation:** Avoid invoking a shell with user-controlled input. Use a library/API for the required operation, validate input against a strict allowlist, and pass arguments as an array when launching a process. Run the application with least privilege, and review logs and scripts for exposed operational details.

## Privilege escalation lesson

The lab also illustrated how leftover shell history and maintenance-script documentation can reveal sensitive paths and workflows. Remove or protect operational history, review maintenance scripts, and ensure privileged automation cannot be influenced by untrusted users or input.

## Flags

Flags are omitted from this public summary.

## Lessons learned

- Never ship security-sensitive signing keys to a browser.
- Validate security decisions on the server, not in client-controlled state.
- Do not construct shell commands by concatenating user input.
- Apply least privilege and audit histories, scripts, and maintenance processes.
