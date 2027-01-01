# swisstronik5 Constitution

These are the rules that every change to this project must follow. A "testnet" is a practice blockchain with no real money.

## Core Principles

### I. Secrets stay out of the repository

Private keys and other secrets MUST NOT appear in code, commits, logs or documents. `.env` MUST NOT be committed. It is tracked by git today, so files MUST be staged by name until that is fixed.

Why: anyone who has a wallet's key controls the wallet, and git history keeps what was committed.

### II. Sending transactions is a deliberate act

Deploying, minting and burning MUST happen only when a task asks for it. Automated tests MUST run on a local chain, never on the live testnet.

Why: a sent transaction cannot be taken back, and `hardhat.config.ts` makes the testnet the default.

### III. Keep private data private, and be honest about the limits

Calls to the deployed contract MUST encrypt their data with `@swisstronik/utils`. Documents and messages MUST NOT claim more privacy than exists: `ownerOf` and events are public.

Why: privacy is the point of this NFT.

### IV. Access rules are enforced by the contract

Only the owner may mint, only the holder may burn, and `balanceOf` answers only for the caller. A change to these rules MUST have a new ADR (a short record of a decision).

Why: anyone can call a contract directly, so checks in scripts protect nothing.

### V. Contract changes are tested

Every change to contract behaviour MUST come with tests of what is allowed and what is refused. Behaviour that only exists on Swisstronik and cannot be tested locally MUST be named as untested.

Why: the contract cannot be upgraded after it is deployed, and it has no tests today.

## Technical Constraints

- Solidity 0.8.20 as set in `hardhat.config.ts`, OpenZeppelin Contracts 5.
- Hardhat 2 with TypeScript scripts and ethers 6.
- The only target network is the Swisstronik testnet. Moving to a network with real money needs a new decision and a security review.

## Development Workflow

- Work on a branch. Do not push to `main` or force-push.
- Keep each change small and review it against the checklist in `AGENTS.md`.
- Say which commands were run and what they showed. Do not report a check as passed if it was not run.

## Governance

This constitution comes before other project habits, including steps in `README.md`. Changing it needs the CEO's approval, a new version number and a short reason. Reviewers check each change against it.

**Version**: 1.0.0 | **Ratified**: pending CEO approval at the `onboarding` gate | **Last Amended**: 2027-01-01
