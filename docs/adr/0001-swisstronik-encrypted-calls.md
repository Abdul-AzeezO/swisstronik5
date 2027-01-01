# ADR: Use Swisstronik with encrypted call data

## Status

accepted (recorded after the fact from the code)

## Context

The project is a Swisstronik testnet task to deploy a private NFT. The README names the task. The files do not record any further reason for choosing this network.

## Decision

Deploy to the Swisstronik testnet, and encrypt call data to the deployed contract with `@swisstronik/utils`.

## Alternatives considered

- Status quo: send plain, unencrypted calls, as on an ordinary Ethereum-style chain. This would not hide call data, which a private NFT needs.
- No other network or privacy method is recorded.

## Consequences

Call data for mint, burn and balance reads is encrypted. Each of those scripts needs its own encryption step and depends on the Swisstronik RPC endpoint. Events and `ownerOf` stay public, so privacy is only partial.
