# IEEE-754 Binary32 (FP32) Normalization & Inverse Math Zero-NOT Boolean Circuits (`rsqrt`, `rcp`, `erf`, `atan` — Exhaustively Proven `<= 1 ULP` over All `2^32` Inputs)

Eight verified, zero-NOT, zero-dead-gate straight-line Boolean circuits over `{AND, XOR, XNOR}` implementing four foundational **IEEE-754 binary32 (FP32) normalization, statistical, and inverse mathematical functions** for privacy-preserving Transformer inference (RMSNorm, LayerNorm, Softmax), secure multi-party computation (MPC), and scientific computing:

- **`fp32_rsqrt(x) = 1 / sqrt(x)`** (RMSNorm, LayerNorm, cosine-similarity & L2 vector normalization)
- **`fp32_rcp(x) = 1 / x`** (Softmax & attention denominator inversion, fixed-divisor scaling)
- **`fp32_erf(x) = (2 / sqrt(pi)) * integral_0^x e^(-t^2) dt`** (exact Gaussian error function & normal CDF)
- **`fp32_atan(x) = arctan(x)`** (inverse tangent, angle recovery, robotics & signal processing)

Every circuit in this release has been **exhaustively evaluated across all `2^32 = 4,294,967,296` possible IEEE-754 binary32 bit patterns** (`8 x 2^32 = 34,359,738,368` total evaluations), proving **`max_ULP = 1` (`0` errors `>= 2 ULP`)** across the entire float32 universe including subnormal inputs, subnormal outputs (`fp32_rcp`), and exact signed-zero / infinity / NaN semantics.

## Headline Gains vs Floating-Point Baselines

Standard Boolean MPC circuit libraries (`encryptogroup/ABY`, Demmler et al., ACM CCS 2015) do not ship dedicated circuits for `rsqrt`, `rcp`, `erf`, or `atan`; computing `1/sqrt(x)` requires composing `fp_nostatus_sqrt_32` (`2,455` NL, `AD=197`) and `fp_nostatus_div_32` (`5,395` NL, `AD=296`) for `7,850` NL / `AD=493`, while computing `1/x` invokes general `fp_nostatus_div_32` (`5,395` NL, `AD=296`). Direct table-driven fixed-point evaluation delivers dramatic reductions over both ABY and even compositions of our own companion `verifyhash/ieee754-fp32-boolean-circuits` (`sqrt` `948A`/`AD=94` + `div` `3,106A`/`AD=157` = `4,054A`/`AD=251`):

- **`fp32_rsqrt`** (vs ABY `sqrt + div` = `7,850` NL / `AD = 493`; vs companion `060` `sqrt + div` = `4,054`A / `AD = 251`):
  - `fp32_rsqrt_min_and`: **`1,490` AND** (**`5.27x` fewer** than ABY, `2.72x` fewer than `060` comp), `AD = 87`, `0 NOT`.
  - `fp32_rsqrt_min_ad`: **`1,785` AND** (`4.40x` fewer), **`AD = 44`** (**`11.20x` shallower** than ABY, `5.70x` shallower than `060` comp), `GD = 108`, `0 NOT`.
- **`fp32_rcp`** (vs ABY `div` = `5,395` NL / `AD = 296`; vs companion `060` `div` = `3,106`A / `AD = 157`):
  - `fp32_rcp_min_and`: **`1,626` AND** (**`3.32x` fewer** than ABY, `1.91x` fewer than `060` `div`), `AD = 103`, `0 NOT`.
  - `fp32_rcp_min_ad`: **`1,971` AND** (`2.74x` fewer), **`AD = 59`** (**`5.02x` shallower** than ABY, `2.66x` shallower than `060` `div`), `GD = 125`, `0 NOT`.
- **`fp32_erf`** (direct exact `erf(x)` via `128`-entry `erf(|x|)/|x|` on `[0, 1)` + zero-shift `256`-entry dyadic table on `[1, 4)`, saturating to `+-1.0` for `|x| >= 4`):
  - `fp32_erf_min_and`: **`4,533` AND**, `AD = 139`, `0 NOT`.
  - `fp32_erf_min_ad`: **`5,270` AND**, **`AD = 82`**, `GD = 202`, `0 NOT`.
- **`fp32_atan`** (direct exact `atan(x)` via `|x| > 1` reciprocal reduction `pi/2 - atan(1/|x|)` + single shared `[0, 1]` degree-2 table):
  - `fp32_atan_min_and`: **`4,266` AND**, `AD = 177`, `0 NOT`.
  - `fp32_atan_min_ad`: **`5,019` AND**, **`AD = 101`**, `GD = 236`, `0 NOT`.

## Complete Circuit Table (`32 -> 32` bits, `0` NOT, `0` dead gates)

All metrics below are computed directly from `circuits/index.json` and verified by `verify_exhaustive_fp32_norm_inv_2p32.c`:

| Circuit | `#AND` (vs ABY) | `AD` (vs ABY) | Total Gates | `GD` | Exhaustive `2^32` Proof |
| --- | ---: | ---: | ---: | ---: | :---: |
| `fp32_rsqrt_min_and` | **`1,490`** (`5.27x` vs `7,850`) | **`87`** (`5.67x` vs `493`) | `7,289` | `265` | **`<= 1 ULP`** (`94.84%` `0-ULP` on all `2^32`) |
| `fp32_rsqrt_min_ad` | **`1,785`** (`4.40x` vs `7,850`) | **`44`** (`11.20x` vs `493`) | `7,598` | `108` | **`<= 1 ULP`** (`94.84%` `0-ULP` on all `2^32`) |
| `fp32_rcp_min_and` | **`1,626`** (`3.32x` vs `5,395`) | **`103`** (`2.87x` vs `296`) | `6,152` | `300` | **`<= 1 ULP`** (`90.38%` `0-ULP` on all `2^32`) |
| `fp32_rcp_min_ad` | **`1,971`** (`2.74x` vs `5,395`) | **`59`** (`5.02x` vs `296`) | `6,457` | `125` | **`<= 1 ULP`** (`90.38%` `0-ULP` on all `2^32`) |
| `fp32_erf_min_and` | **`4,533`** | **`139`** | `17,271` | `425` | **`<= 1 ULP`** (`95.71%` `0-ULP` on all `2^32`) |
| `fp32_erf_min_ad` | **`5,270`** | **`82`** | `18,057` | `202` | **`<= 1 ULP`** (`95.71%` `0-ULP` on all `2^32`) |
| `fp32_atan_min_and` | **`4,266`** | **`177`** | `15,536` | `556` | **`<= 1 ULP`** (`98.04%` `0-ULP` on all `2^32`) |
| `fp32_atan_min_ad` | **`5,019`** | **`101`** | `16,384` | `236` | **`<= 1 ULP`** (`98.04%` `0-ULP` on all `2^32`) |

> **IEEE-754 Semantics & Special-Value Convention:** All inputs and outputs use LSB-first IEEE-754 binary32 layout. Every `NaN` input emits canonical quiet `NaN` (`0x7FC00000`). Special-value rules follow IEEE 754-2019: `rsqrt(+-0) = +-Inf`, `rsqrt(x < 0) = NaN`, `rsqrt(+Inf) = +0.0`; `rcp(+-0) = +-Inf`, `rcp(+-Inf) = +-0.0`, `rcp(subnormal)` overflows cleanly to `+-Inf`, and `rcp(|x| >= 2^126)` produces exact `<= 1 ULP` subnormal outputs down to `2^-149`; `erf(+-0) = +-0`, `erf(+-Inf) = +-1.0`; `atan(+-0) = +-0`, `atan(+-Inf) = +-pi/2`.

## Constructions and Attribution

> **Scope and attribution note:** These circuits instantiate established table-driven elementary-function approximation and binary arithmetic techniques—subnormal CLZ normalization, `256`-entry (`k=8`, `268`-AND one-hot decoder) degree-2 Chebyshev LUT for `rsqrt` (indexed by `(e_unbiased & 1, m[22:16])`), `128`-entry (`k=7`, `139`-AND one-hot decoder) degree-2 Chebyshev LUT for `rcp` (indexed by `m[22:16]`), zero-AND 4-wire-block shared-XOR ROMs, symmetric upper-half Wallace squarers and truncated Wallace multipliers (Wallace 1964) with guard columns and mean-bias compensation, cancellation-free `erf(a) = a * (erf(a)/a)` on `[0, 1)` (`128` bins) paired with a zero-shift `256`-entry dyadic degree-2 Chebyshev table on `[1, 2) U [2, 4)` (saturating to `+-1.0` for `|x| >= 4`, where `erf(4) = 1.0` in binary32), exact reciprocal argument reduction `atan(a) = pi/2 - atan(1/a)` for `a > 1` using an embedded `1/a` degree-2 LUT feeding a shared `[0, 1]` `128`-entry `atan(r)/r` core, and Sklansky (1960) parallel-prefix adders—as concrete, zero-NOT `{AND, XOR, XNOR}` netlists. Related PPML frameworks (SIRNN, SecFloat, PUMA) use interactive secret-sharing / LUT protocols rather than standalone pure Boolean netlists. No claim of global gate-count or depth optimality is made.

## Exhaustive `2^32` Verification (34,359,738,368 Evaluations)

Every single one of the 8 `.slp` circuits in this repository has been **exhaustively evaluated across all `2^32 = 4,294,967,296` IEEE-754 binary32 bit patterns** (`8 x 2^32 = 34,359,738,368` total evaluations, `0` errors `>= 2 ULP`, exact bit-for-bit `min_and === min_ad` equivalence across all `2^32` inputs) via the bundled zero-dependency C/OpenMP verifier:

```bash
# Quick standalone Python check (4,096 targeted + random vectors, stats, filename parity, negative controls):
python3 verify_fp32_norm_inv.py
sha256sum -c SHA256SUMS

# Full exhaustive 2^32 proof across all 8 circuits (34,359,738,368 evaluations):
gcc -O3 -march=native -fopenmp verify_exhaustive_fp32_norm_inv_2p32.c -lm -o verify_exhaustive_fp32_norm_inv_2p32
./verify_exhaustive_fp32_norm_inv_2p32
```

## References

- IEEE, *IEEE Standard for Floating-Point Arithmetic*, IEEE Std 754-2019.
- D. Demmler, G. Dessouky, F. Koushanfar, A.-R. Sadeghi, T. Schneider, and S. Zeitouni, *Automated Synthesis of Optimized Circuits for Secure Computation*, ACM CCS 2015 (`encryptogroup/ABY`).
- P. T. P. Tang, *Table-Driven Implementation of the Exponential Function in IEEE Floating-Point Arithmetic*, ACM Trans. Math. Softw. 15(2), 1989; *Table-Lookup Algorithms for Elementary Functions and Their Error Analysis*, IEEE ARITH-10, 1991.
- D. Rathee, M. Rathee, R. K. K. Goli, D. Gupta, R. Sharma, N. Chandran, and A. Rastogi, *SIRNN: A Math Library for Secure RNN Inference*, IEEE S&P 2021.
- D. Rathee, A. Bhattacharya, R. Sharma, D. Gupta, N. Chandran, and A. Rastogi, *SecFloat: Accurate Floating-Point Meets Secure 2-Party Computation*, IEEE S&P 2022 (IACR ePrint 2022/322).
- Y. Dong, W. Lu, Y. Zheng, H. Wu, D. Zhao, J. Tan, Z. Huang, C. Hong, T. Wei, and W. Chen, *PUMA: Secure Inference of LLaMA-7B in Five Minutes*, arXiv:2307.12533, 2023.
- J.-M. Muller, *Elementary Functions: Algorithms and Implementation*, 3rd ed., Birkhäuser, 2016.
- C. S. Wallace (1964); J. Sklansky (1960).

## License

MIT License — see [LICENSE](LICENSE).
