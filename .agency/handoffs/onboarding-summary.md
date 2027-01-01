# Onboarding summary

## Overview

Repository: swisstronik5. Mode: live. Cycle 1, revision 1.
Components found: ..

## Deliverables

- .agency/onboarding-inventory.json
- .agency/baseline.json
- .agency/handoffs/baseline-report.md
- .agency/handoffs/codebase-map.md
- .agency/handoffs/imported-context.md
- .agency/handoffs/onboarding-rules.md
- AGENTS.md
- .specify/memory/constitution.md
- .agency/handoffs/as-built-spec.md
- .agency/handoffs/health-review.md
- docs/adr/0001-swisstronik-encrypted-calls.md (historical ADR, status accepted)
- docs/adr/0002-hardhat-typescript-toolchain.md (historical ADR, status accepted)
- docs/adr/0003-nft-access-rules.md (historical ADR, status accepted)

## Rules packs and project rules

No rules pack selected. - none: this is a Solidity smart contract with Node and TypeScript scripts, built with Hardhat. No pack in the catalog covers Solidity, Hardhat or plain Node. Not picked: - apps_script: there is no Google Apps Script or Google Sheets. - flutter: there is no Dart code or mobile app. - jaspr: there is no Dart code or web app. - java: there is no Java code. - supabase: there is no database or Supabase backend.

AGENTS.md changes: There was no existing `AGENTS.md`, so nothing had to be kept. I created it from the code, `README.md`, the codebase map, the imported context and the three ADRs in `docs/adr/`.

Constitution: I created `.specify/memory/constitution.md`, as none existed. Its principles are proposed from the risks seen in the files. The project had no written rules before, so please check them at the `onboarding` gate. Follow-up work to consider (none of it was done here): - `.env` is tracked by git and there is no `.gitignore`. Stop tracking `.env` and add a `.gitignore`. If a real key was ever committed, treat it as leaked and move to a new wallet. - `node_modules/` is committed to git. Stop tracking it. - There are no tests for `PrivateNFT`. `test/Lock.ts` and `ignition/modules/Lock.ts` are leftover samples for a contract that does not exist. - The README tells users to run `git add .`, which can stage `.env`.

## Baseline status

failed: 0, missing_tests: 1, passed: 0, skipped: 0, unavailable: 0.
Pre-existing failures: none.

## Health report

Tests found: 0.

Code review: 10 finding(s) (1 high, 5 medium, 4 low).
- high: The secret file is tracked by git and nothing stops it being committed (README.md:117)
- medium: The balance check will probably always fail (scripts/balance-of.ts:38)
- medium: The balance restriction gives little or no privacy (contracts/PrivateNft.sol:32)
- medium: No tests for minting, burning or balance access (contracts/PrivateNft.sol:15)
- medium: The live testnet is the default network (hardhat.config.ts:10)
- medium: The burn script always destroys token 1 and does not check the result (scripts/burn.ts:41)
- low: A missing key is not checked (hardhat.config.ts:15)
- low: A successful mint can go unrecorded (scripts/mint.ts:57)
- low: Deploy overwrites the saved address on any network (scripts/deploy.ts:21)
- low: Hundreds of indirect packages are listed as direct dependencies (package.json:23)

## As-built specification

Written at .agency/handoffs/as-built-spec.md.

## Risks and CEO review checklist

- [ ] The Codebase Map names every app and service you know about.
- [ ] The historical ADRs match decisions you remember making.
- [ ] The baseline failures are really old, not caused by the agency.
- [ ] The rules packs and AGENTS.md fit how you want work done here.
