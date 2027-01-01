# AGENTS.md

Rules for every AI agent that works in this project. The project's main rules are in `.specify/memory/constitution.md`. Past decisions are in `docs/adr/`.

## Architecture and layout

This project deploys a "private" NFT (a unique token on a blockchain) to the Swisstronik testnet (a practice network with no real money). It has no frontend or server.

- `contracts/PrivateNft.sol`: the `PrivateNFT` smart contract (a program that runs on the blockchain).
- `scripts/`: one file per task: `deploy.ts`, `mint.ts` (create a token), `burn.ts` (destroy a token), `balance-of.ts` (count your tokens).
- `utils/deployed-address.ts`: the contract address. `deploy.ts` overwrites it; the other scripts read it.
- `utils/tx-hash.txt`: a log of mint links. `mint.ts` adds to it.
- `hardhat.config.ts`: build and network settings. The only configured network, `swisstronik` (chain id 1291), is also the default.
- `artifacts/`, `cache/`, `typechain-types/`: made by compiling. Never edit them by hand. They are committed to git.
- `node_modules/`: installed packages, also committed to git. Never edit or stage changes there.
- `test/Lock.ts`, `ignition/modules/Lock.ts`: leftover sample files for a contract that is not here. Do not copy them as examples.

Layer rules:

- On-chain rules (who may mint, burn or read) live in the contract, not in scripts.
- Scripts take the contract address from `utils/deployed-address.ts`. Do not hard-code it.

## Conventions

- Never read, print or commit `.env`, and never write a key into code, logs or documents. The key is `PRIVATE_KEY` in `.env`, without a leading `0x` (the config adds it).
- `.env` is tracked by git and there is no `.gitignore`. Stage files by name. Never use `git add .` or `git commit -a`, even though the README shows `git add .`.
- Encrypt call data with `@swisstronik/utils` for every call to the deployed contract.
- Keep the access rules: only the owner mints, only the holder burns, and `balanceOf` only answers for the caller. Changing them needs a new ADR.
- Privacy is partial: `ownerOf` and events are public. Never claim that ownership is hidden.
- The contract is not upgradeable. A contract change only takes effect after a new deploy, which gives a new address.
- Do not deploy, mint or burn unless the task asks for it. These send real testnet transactions from the owner's wallet.
- Write scripts in TypeScript with ethers 6. Match the existing style: 2 spaces, single quotes, no semicolons.
- Add a package only when the code imports it or a tool needs it. The dependency list is already bloated.

## Docs sources

No official agent skill is recorded for this project. Read the official docs for the versions in `package.json`:

- Swisstronik official documentation, for encrypted calls (the project records no docs address).
- Hardhat 2: https://hardhat.org/docs
- ethers 6: https://docs.ethers.org/v6/
- OpenZeppelin Contracts 5: https://docs.openzeppelin.com/contracts/5.x/

## Commands

None of these were run during onboarding.

- Install: `npm install`
- Compile: `npm run compile` (rewrites committed generated files)
- Deploy: `npm run deploy` (live testnet; overwrites the saved address)
- Mint: `npm run mint` (live testnet)
- Burn: `npm run burn` (live testnet; always burns token 1)
- Read balance: `npm run balance-of` (live testnet; may not work as written, see the codebase map)
- Test: there is no working test command. `npm test` only prints an error. When you add tests, run them on the local chain with `npx hardhat test --network hardhat`. A plain `npx hardhat test` targets the live testnet.
- Lint and type check: no script is set up.

The config builds an account from `PRIVATE_KEY` on every run, so Hardhat commands will probably fail when it is not set. For local work, use a throwaway key that holds nothing. Never ask for the owner's key.

## Review checklist

- No `.env`, key or secret is in the diff.
- No changes under `node_modules/` are in the diff.
- Generated files changed only because the contract or compiler settings changed.
- Calls to the deployed contract still encrypt their data.
- Mint, burn and balance access rules are unchanged, or a new ADR explains the change.
- A contract change comes with tests, and says whether a redeploy is needed.
- `utils/deployed-address.ts` changed only because of an intended deploy.
- Tests do not touch the live testnet.
- Claims about privacy match what is really hidden.
