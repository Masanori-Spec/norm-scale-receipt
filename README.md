# NormScaleReceipt

[配布ZIPをダウンロード](./NormScaleReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A local regression workbench for migrations between **direct sum-of-squares**, **max-scaled sum-of-squares**, and **math.hypot** for vector lengths. It exposes squared-term underflow/overflow, intermediate rounded components, block grouping and exact mathematical reference differences. Preserve declared observations using minimum permitted policy changes. This is a bounded synthetic-fixture compatibility checker, not a general geometry engine, numerical-accuracy proof or safety-critical validator.

**Verified on CPython 3.12.16:** direct square-sum on (1e300, 1e300) yields infinity while math.hypot yields a finite norm. Direct square-sum on (1e-300, 1e-300) yields zero; max-scaled norm yields binary64 word 01ae4e8d12762226, while math.hypot and exact nearest yield 01ae4e8d12762225. A grouped hypot can also differ from full-vector nearest because each chunk length is rounded. Three smallest positive subnormal components give full-vector two units, but two-component grouping gives one unit.

## Run offline

Requirements: CPython 3.12 with IEEE binary64, round-to-nearest and matching semantic probes. Verified CPython 3.12.16. Standard library only; no accounts, network, extra package, arbitrary code or external services. Extract ZIP into a fresh directory.

```sh
python3 -B norm_scale.py plan examples/01-naive-overflow-vs-hypot.json --out receipt.json --export replay
python3 -B norm_scale.py check examples/01-naive-overflow-vs-hypot.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir rerun
```

Fresh paths required; no overwrite. Success exports standalone replay, full trace, contract-derived recipe, observations, raw report bytes (one 16-digit lowercase big-endian binary64 result word + LF per vector) and norms JSON. These are application report bytes, not output from math.hypot itself. Shared diagnostic field names exit_code/stderr_hex refer to app diagnostic status, not subprocess status/stderr. Plan/replay exit 0 certified, 3 HOLD, 2 malformed input or I/O. Check recomputes the receipt including HOLD and returns 0 if verified. A HOLD never exports accepted results.

## Contract v1

- 1–48 independent sites; old plus 1–5 distinct choices; choice 0 candidate. Stage 0 empty; each subsequent site evaluates selected fixture batch independently.
- Policy: batch A/B/C/S/O, method naive/scaled/hypot, order forward/reverse/ascending_abs/descending_abs (stable for absolute ties), group integer 0–8. naive uses positive magnitude components, rounded multiplication x*x, left fold from +0.0 and math.sqrt. It does **not** use Python 3.12 compensated sum or exponentiation. scaled divides magnitudes by max magnitude (all-zero/empty gives zero ratios), squares, left-adds and square-roots, then multiplies by max. hypot invokes real math.hypot(*components). No NumPy or other vector API assumed.
- group=0 evaluates full reordered vector in one block, including empty vector. group>0 computes contiguous chunks (up to group components), then the same norm method of ordered rounded block lengths without reordering them. Empty grouped vector has no blocks and zero final norm. Norm of block norms agrees mathematically with original exact norm only if no numerical errors: actual block rounding may lose information. Companion actual unpartitioned math.hypot in original order always checked separately.
- Fixtures: 1–6 names, exactly five batch lists and probes. Each batch <=12 ordered vectors; each <=16 component literals; fixture <=96 total components and <=4096 total literal characters, <=48 per literal. Probe <=16 unique lowercase hex byte strings of length 1–8. Literal decimal strings with optional sign/fraction/e/E exponent (1–3 exponent digits), or bits: followed by 16 lowercase hexadecimal digits. **Finite represented component magnitude <=2^1000**. NaN/inf, decimal overflow, larger magnitude, JSON numeric atoms, arbitrary expressions/whitespace excluded. Decimal underflow to signed zero allowed with exact represented word retained. True norm <=4*2^1000, safely below overflow; intermediate naive squares/output may be +inf, recorded as observable behavior rather than an input error.
- Views 1–60 named id/fixture/stage/metric/target (old or candidate hard, soft for tie-break). At least one hard target. count requires declared byte probe (non-overlapping report-byte occurrences). Metrics: state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count, parts, vector_count/component_count, records, result_bits/nearest_bits/nearest_differences, squared_dyadics, squared_residuals, rank_deltas, ordered_indices, block_results, group_count, zero_count, infinite_count, zero_square_count, infinite_square_count, value_evidence, diagnostic, unsafe_hex.
- Each record retains original literal and bit words, ordered original indices, block results/indices, final (if grouped) reduction detail, final word, companion hypot word, exact squared norm and result squared residual (represented output square minus exact original square). Exact squared values/residuals are reduced dyadic pairs [signed odd integer coefficient string, exponent of two integer], ["0",0] for zero. If result infinite, residual and rank delta null. Dyadics are exact on represented binary64 input values, not the original decimal text. The residual is **not** direct distance error because exact norm may be irrational. nearest_bits is exact mathematical square root rounded to nearest-even binary64; rank_delta is signed integer difference of the positive result word vs nearest word (null for infinity). Nearest result can have a nonzero squared residual.
- Per naive/scaled block observations: actual intermediate multiplications, max scale/ratio bits for scaled, total and square root bit, square-zero count for nonzero incoming magnitudes (includes loss at ratio stage for scaled), square-infinity count. These may include reduction of intermediate +inf for naive grouped mode. Counts cover selected blocks + final reduction only. hypot exposes result bit and not internal square/ratio state. All methods record block exact squared values and nearest bit.
- Model: direct arithmetic uses ordinary binary64 operations and integer-quantized exact sqrt of rounded sum. hypot model requires true nearest-even output, not just documented typical accuracy. The official docs state error under 1 ULP for modern hypot and almost always correctly rounded; **not every runtime must equal nearest**. We compare exact returned words and every exposed intermediate stage with actual native call. If any actual result fails comparison (including companion hypot), status native_mismatch, HOLD with actual/model evidence, no export. We do not count a mismatched hypot as a certified exact result. Unknown runtime or execution error also HOLD; successful identical policies cached within a single fixture trace. Observed differences among valid naive/scaled/grouped outputs and exact nearest are not model mismatches.
- Optimize lexicographically: fewer sites changed from candidate, then fewer all-view changes vs candidate, then choice-index vector. Hard target views preserved. Full first successful depth required; cap at most 10,000 candidate vectors (default 10,000), HOLD when proof incomplete. JSON inputs/receipts 6 MB cap. Proof limited to declared fixtures and policy choices.

## Verification and sources

```sh
python3 -B tests/oracle.py
python3 -B tests/matrix.py
python3 -B tests/release.py
sha256sum -c SHA256SUMS
```

Primary reference [Python 3.12 math.hypot](https://docs.python.org/3.12/library/math.html#math.hypot) (n-dimensional norm and accuracy), [math.sqrt](https://docs.python.org/3.12/library/math.html#math.sqrt). The built-in already computes a robust norm; no faster or new geometry algorithm is claimed. This workbench adds bit/operation/partition witness and bounded minimum permitted migration repair.

Independent oracle parses Decimal/Fraction, models binary64 intermediate additions/multiplications/divisions by explicit nearest-even word quantization, finds square-root nearest using integer comparisons with monotonic word binary search and exact midpoint, verifies exact squared residual and full candidate Cartesian optimizer; production uses integer root quantization and native primitive arithmetic. Actual CPython hypot and sqrt plus defined ordinary-arithmetic methods compared to both. Synthetic only. See VALIDATION.md and verification JSON. No general claim for untested versions, platforms, NaN/inf inputs, vectors beyond bounds, integer exact geometry or safety-critical calculations. MIT, reused MIT scaffold notices retained; CPython external, not bundled.
