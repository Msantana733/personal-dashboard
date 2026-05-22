# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

A self-hosted web dashboard as a central place to find services and files, accessible via VPN.

## Current State

This repository is in its initial phase — no application code exists yet. The `.gitignore` is pre-configured for the Node.js ecosystem and covers common JS/TS frameworks (Next.js, Nuxt, SvelteKit, Vite, etc.).

When a framework and tooling are chosen, update this file with:
- The specific framework and why it was chosen
- Build, dev-server, lint, and test commands
- Any environment variables required (reference `.env.example` if present)
- Key architectural decisions (routing conventions, data-fetching patterns, state management)
