# clone-lin-fluid-xprice

Experimental **LIN** clone of Fluid `LiquidityCalcs.calcExchangePrices`
borrow-ceil + supply-floor (uint64-scale).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Instadapp/fluid-contracts-public](https://github.com/Instadapp/fluid-contracts-public) `404d73f91e6806f881f8dabeb30494f93f9e99b7`
  - `contracts/libraries/liquidityCalcs.sol` sha256 `fe6830ff3b2f44cd174b047e973a64a3c8da73607ea13cd306743e68953fc377` blob `5f637b4a2567ed25af69394d421f28cde5b699d8`
  - License BUSL-1.1. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_fluid_xprice.lin`](src/lin_fluid_xprice.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/fluid_xprice_c11.c`](test/oracles/fluid_xprice_c11.c)
- **Transpilable kernel:** [`test/oracles/fluid_xprice_kernel.c`](test/oracles/fluid_xprice_kernel.c)
- **Proofs (lin-open only):** `examples/fluid_xprice/` and `make fluid-xprice-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256. Not a production Liquidity pool.

Named goldens (uint64-scale, `1e6 = 1.0`, half year = 15768000 s):

| id | inputs | result |
|---|---|---|
| borrow 40% half year | price=1e6 rate=4000 | **1200000** |
| supply 40% 0 fee 100% util | 1e6 | **1200000** |
| supply 40% 10% fee 60% util | 1e6 fee=1000 util=6000 | **1108000** |
| comment ratios 25%/20% | sratio=2500 bratio=2000 | **1112500** |
| dt=0 / rate=0 | 1e6 | **1000000** |
| zero price | 0 | **ok=0** |
| inverted ratio | sratio=-1 | **ok=0** |

Prices / rate / fee / util / dt / ratios are arguments
(Solidity uses packed `exchangePricesAndConfig`, `block.timestamp`, and `BigMathMinified`).
`7e18+3e18` fail-closes while naive i64 wraps. Distinct from Chainlink OCR median.

## Reproduce proofs (in lin-open)

```
make fluid-xprice-proof
```

## Not claimed

Packed uint256 / `block.timestamp` / `BigMathMinified` / 1e12 precision / 1e27 inverted ratios.
LIN replacing Fluid, Instadapp, or the EVM. TVL or dollar savings. zk soundness.
Hidden Liquidity SLOADs. DEX vault math.
