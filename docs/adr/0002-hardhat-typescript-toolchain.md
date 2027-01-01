# ADR: Use Hardhat with TypeScript

## Status

accepted (recorded after the fact from the code)

## Context

The project needs to compile, deploy and call a Solidity contract.

## Decision

Use Hardhat 2 with TypeScript scripts and ethers 6.

## Alternatives considered

- Status quo: keep the current toolchain as it is. It is the only option the files show.
- No other tool is recorded as considered.

## Consequences

Tasks run through `npm run` scripts. Network settings live in `hardhat.config.ts`. Because the default network is the testnet, tests and scripts must be run with care.
