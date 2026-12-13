# clone-lin-uniswap-v4-safecast

Experimental **LIN** clone of Uniswap v4 `SafeCast` leftover (uint64-scale
signed-family overflow gate).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/SafeCast.sol` sha256 `c1a815a41607be5b4c86ca588a951f368156da8ee21bdfc18b5d51b58a0f27be` blob `118b02cd1bdafa7333785b4b081e9d411e8afc85`
  - License MIT. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_safecast.lin`](src/lin_uniswap_v4_safecast.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_safecast_c11.c`](test/oracles/uniswap_v4_safecast_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_safecast_kernel.c`](test/oracles/uniswap_v4_safecast_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_safecast/` and `make uniswap-v4-safecast-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint160/int128. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale leftover of toUint160/toUint128/toInt128/toInt256;
bound 32768 leftover of `1 << 127`):

| id | inputs | result |
|---|---|---|
| to_u16(10000) | leftover of toUint128 liquidity | **10000** |
| to_u16(256) | leftover of toUint160 price | **256** |
| to_i16(-1000) / to_i16(997) | leftover of signed swap amounts | **-1000** / **997** |
| to_i16(I16MIN) | signed min leftover of int128.min | **-32768** |
| to_u16_from_i(-1) | leftover of toUint128(int128) | **ok=0** |
| to_i16_from_u(32767) / 32768 | leftover of toInt128(uint256) | **32767** / **ok=0** |
| to_i64_from_u(WAD) | leftover of toInt256 | **1000000000000000000** |
| WAD unsigned-16 | | **ok=0** |

Operand `x` is a function argument (Solidity uses uint256/uint160/int128
assignment plus CustomRevert). Distinct from LFJ SafeCast leftover
(unsigned-only n in {8,16,24,32,40,48,56}).

## Reproduce proofs (in lin-open)

```
make uniswap-v4-safecast-proof
```

## Not claimed

uint256 / uint160 / uint128 / int256 / int128 / CustomRevert / `1 << 127`.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
LFJ SafeCast leftover (cloned separately).
