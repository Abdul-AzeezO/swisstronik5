# ADR: Owner-only minting and self-only balance reads

## Status

accepted (recorded after the fact from the code)

## Context

The contract is meant to be a private NFT. It has to decide who can create, destroy and count tokens.

## Decision

Only the contract owner can mint, only a token's holder can burn it, and `balanceOf` only answers for the caller's own address.

## Alternatives considered

- Status quo: keep the standard OpenZeppelin ERC721 `balanceOf`, which anyone can read for any address. The code overrides it instead.
- No other access design is recorded.

## Consequences

Tools that read other people's balances will get an error. `ownerOf` and events remain public, so ownership can still be worked out. The contract is not upgradeable, so changing these rules means deploying a new one.
