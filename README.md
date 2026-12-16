# ShoplyToken (SPLY) - Contract Source

Verified source code of the ShoplyToken (SPLY) ERC-20 token on Base.

## Addresses (Base, chain id 8453)

- Token (SPLY): `0xFb2C88815167e191F82571b38588A442a1104eaC`
  - This is a minimal proxy (clone) that delegates all calls to the implementation below.
- Implementation (`ERC20Asset`): `0x2bb625daa0a9dd2c69939cbd6c2dbae2ac6667ac`

## Verification

- Sourcify (exact match): https://repo.sourcify.dev/8453/0x2bb625daa0a9dd2c69939cbd6c2dbae2ac6667ac
- Basescan (token): https://basescan.org/token/0xFb2C88815167e191F82571b38588A442a1104eaC

## Compiler

- Solidity `0.8.30+commit.73712a01`
- Optimizer enabled, 100000 runs, `viaIR: true`, EVM version `paris`
- Main contract: `src/assets/ERC20Asset.sol:ERC20Asset`
- Full settings: `compiler-settings.json`

The files in this repository are identical to the verified sources above.

## Token facts

- Total supply: 33,000,000 SPLY (fixed)
- Ownership: renounced
- Buy/sell tax: 0%

Website: https://shoplytoken.com
