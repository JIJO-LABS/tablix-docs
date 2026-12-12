# Part 8 · Reference details

## 28. STATS values — complete list {#stats-values}

### Distribution stats (per stub row)

| Stat | Meaning |
|------|---------|
| `n` | The count in the cell: respondents on an unweighted table, the **weighted count** when a `WEIGHT` is on (the count the Output screen shows, and every other format). |
| `col_pct` | Column %: the cell's count as % of the column base (weighted under a weight). |
| `row_pct` | Row %: the cell's count as % of the row total. |
| `weighted_n` | Sum of weights (requires `WEIGHT`). On a weighted table it is the same line as `n`: asking for both prints one count line. |
| `sig` | Significance flags (see below). |

**`sig`** — distribution rows use a pooled two-proportion **Z-test** (overlap-adjusted
when banner columns share respondents); a Mean row uses an independent-samples
(**Welch**) t-test. Columns are lettered in the header as `Label (B)`; a cell flagged
`B` is significantly **higher** than column B at the `SIG_CONFIDENCE` level
(UPPERCASE = high CL, lowercase = low CL in dual mode). Which columns are compared
follows `SIG_COMPARE` — `segment` (within each banner group), `all` (every column),
`total` (each vs the rest of the sample: the Total minus that column), or `prior` (**wave-on-wave**: each column vs the one
immediately to its left, within each segment, treated as independent samples —
approximate for same-respondent panel data; see [setup-blocks §8](setup-blocks.md#config)).
A banner column below the table's `MIN_BASE` is excluded from testing. The letters
render on their own row beneath each stub's count and percentage rows; multiple letters
are separated (`B/C`).

Columns that hold the **same respondents** (a stacked `LEVEL` banner split by product, a
`TYPE GRID`) are tested as independent samples unless `CONFIG SIG_PAIRED true`, which uses a
paired test for every column pair that shares respondents — McNemar's z for proportions,
the paired t for means (see [setup-blocks §8](setup-blocks.md#sig-paired)).

#### Significance strategy {#sig-strategy}

Eight `CONFIG` knobs tune *how* the test is run and shown (all default to the status quo
except `SIG_MEAN_TEST`, whose default is the more honest exact-t). Full table:
[setup-blocks §8](setup-blocks.md#config).

| `CONFIG` knob | Values (default **bold**) | What it changes |
|---------------|---------------------------|-----------------|
| `SIG_TAILS` | **`2`** \| `1` | Two-tailed vs one-tailed (directional). One-tailed halves the p-value (cut drops from `z₀.₀₂₅` to `z₀.₀₅`), keeping the "higher than" letter convention. Applies to **both** proportion and mean tests. |
| `SIG_MEAN_TEST` | **`exact_t`** \| `normal` \| `pooled_t` | The **Mean** row's test: the exact Student-t at the Welch–Satterthwaite degrees of freedom (`exact_t`, honest at small bases — e.g. df 2 needs `t = 4.30`, not `z = 1.96`), the older normal approximation (`normal`), or the pooled-variance Student t at df = n₁ + n₂ − 2 (`pooled_t`, MRDCL's). Proportions are always normal. |
| `SIG_CORRECTION` | **`none`** \| `bonferroni` \| `bh` | Multiple-comparison correction over the m pairs in each comparison group. `none` = raw α; `bonferroni` = α/m (family-wise error rate); `bh` = Benjamini–Hochberg step-up (false-discovery rate — more powerful than Bonferroni when several differences are real). |
| `SIG_DEFF` | **`1.0`** \| `≥ 1.0` | Design effect — divides the effective bases by DEFF before the statistic (SE inflates by √DEFF). A rough global correction for clustered/complex samples. |
| `SIG_PAIRED` | **`false`** \| `true` | Paired tests for column pairs that share respondents (stacked `LEVEL` and `GRID` tables): McNemar's z / paired t, with partial-overlap forms; pairs that share nobody keep the independent test. Unweighted only. Respondent-level banner tables are unchanged. |
| `SIG_MIN_BASE` | *(unset)* \| `<n> [EFFECTIVE] [PERCENT_ONLY]` | A minimum base for significance only. `EFFECTIVE` compares the Kish effective base, `PERCENT_ONLY` leaves Mean / NPS rows to the statistic. When set, `MIN_BASE` no longer gates significance. |
| `SIG_MARKERS` | **`letters`** \| `plus_minus` | `plus_minus` shows `SIG_COMPARE total` as `+` / `-` with no letters (needs `total` and one confidence level). |
| `WEIGHTED_STD_DEV` | **`effective`** \| `sum_weights` | Display only: the variance behind a weighted table's Std Dev / Std Error rows (`sum_weights` divides by Σw − 1, the MRDCL / SPSS convention). Never used by a significance test. |

**Multiple comparisons in plain terms.** When a table compares many column pairs, some
will look "significant" by chance. `bonferroni` is strict — it guarantees a low chance
of *any* false positive, but kills real findings when there are many columns. `bh`
(Benjamini–Hochberg) instead caps the expected *proportion of mistakes among the cells
you flagged* — so with several genuine differences it keeps far more power than
Bonferroni while still controlling error. Both run **per comparison group** (the same
cliques `SIG_COMPARE` defines), so the family size is the group's pair count, never the
whole table.

The text-renderer legend names whichever strategy is active beneath the table.

### Summary stats (appended below the distribution; numeric/scored variables)

| Stat | Meaning |
|------|---------|
| `mean` | Arithmetic mean (of scored values, or raw for numeric). |
| `std_dev` | Standard deviation. |
| `std_error` | Standard error of the mean. |
| `median` | Median (50th percentile). |
| `quartile(N)` | Percentile row. **Only `quartile(25)` and `quartile(75)` are built today**; any other N prints no row and the run says so (see the note on requested stats below). |
| `mode` | Most frequent value (on a weighted table, the one with the largest total weight). A tie goes to the lowest value. Tablix 0.10.6 and earlier picked a tied weighted mode at random. |
| `sum` | Σx. |
| `sum_of_squares` | Σx². |
| `error_variance` | Σx² / n (or weighted equivalent). |
| `nps` | Net Promoter Score (see below). |
| `responses` | Total Responses — sum of leaf-stub counts (multi-select item picks), see below. |
| `mean_responses` | Mean Responses — average items picked per respondent, see below. |

!!! note "Notes"

    - <a id="mean-needs-score"></a>**A coded variable needs `SCORE`.** A variable with a value label that is not
      `MISSING` (and every `DERIVE` / `SPREAD` variable) has codes that are names, not quantities: its mean, std dev,
      median and the rest come **only from `SCORE`**. Without one, none is printed and the run says which tables lost
      it. Write `VARIABLE $q SCORE 1..5 END VARIABLE`, or `SCORE` lines in the `DERIVE` or on the `STACK MAP` line.
    - A **number** needs no `SCORE`: a column with no value labels, or one that is `TYPE numeric`, uses its raw
      values. A number column whose special codes are labelled (such as `999 = Refused`) is treated as coded until
      you declare those codes `MISSING` (`TYPE numeric` alone would average the 999s in). A coded column **without**
      labels (a CSV with no codebook) is a number to Tablix, so it still gets a mean of its codes.
    - `RECODE`: when every code gets a new value and no label is written, the new values are numbers (and `INTO` does
      not copy the old `SCORE`s). A `RECODE` that leaves a code as it was keeps the variable coded, and one that writes
      a label makes it coded again.
    - **One case is not reported:** a multi-response variable (`DERIVE` / `SPREAD`) with no `SCORE`, in the same table
      as a variable that does give the figure, simply has no Mean row. A block without a mean is often meant.
    - `DISTRIBUTION` and `ADD DISTRIBUTION` ask about the values themselves, so their statistics use the raw values,
      and `nps` reads the codes. Neither needs `SCORE`.
    - A code you did not score on a scored variable drops out of the mean.
    - **A pooled `ADD` table prints a figure only when every variable can give it.** If one has no `SCORE`, no Mean
      is printed for the block (a mean over some of the variables would be wrong). If one has answers but no answer
      rows, `responses` / `mean_responses` are not printed (they would be short). `ADDTAB` follows the same rule: a
      merged figure is blank where a source with people in that column has none, and the run says so.
    - **A stat you ask for that the table cannot produce is reported, not dropped.**
      If a table's own `STATS` names a stat the table does not build (for example
      `nps` on a `DERIVE` variable, `median` on a number in `STUBS`, or
      `quartile(1)`), the run adds a non-fatal advisory that
      names the table, the stat and what to do instead. It reaches the desktop
      Problems panel, `runner.warnings` and the audit manifest's `n_warnings`. A stat
      that comes only from the global `FORMAT` and is not produced on some tables
      (a global `STATS mean` on a variable with no `SCORE`) gets one
      line per script, not one per table. `nps` also reports answers whose code lies
      outside the NPS bands: a scale stored 1–11 needs
      `NPS PROMOTERS 10..11 DETRACTORS 1..7`. The check covers ordinary banner
      tables. `GRID`, `SUMMARY` and `BREAKS` tables report one thing only, a variable
      that has no `SCORE`; `TURF` tables are not checked.
    - Codes declared
      [`STATS_EXCLUDE`](setup-blocks.md#missing-vs-stats-exclude) are skipped by
      every summary stat while keeping their row and their place in the base — the
      non-response sentinel case (`998` "Do not stock", `999` "Don't know" sharing a
      numeric column). Distinct from `MISSING`, which drops a code from rows, base
      and stats together.
    - All summary stats honour `WEIGHT` (weighted sums / Kish effective base).

#### Showing the contributing score (`SHOW_SCORES`) {#show-scores}

`SHOW_SCORES` (`FORMAT` or per `TABLE`, default **true**) appends each leaf stub's
contributing value in brackets after its label — e.g. `Agree [4]` — so the bracket is a
transparency footnote for exactly what number fed the `mean` row directly below it:

- Shown value = the code's declared `SCORE`. A code with no `SCORE` shows no bracket
  (see [a coded variable needs `SCORE`](#mean-needs-score)).
- **Gated on this table's `STATS` requesting `mean`** — a table without `mean` never
  shows a bracket, regardless of `SHOW_SCORES` or whether the variable has scores
  declared elsewhere. This is per-table, not per-variable: the same scored variable
  tabulated in two tables shows brackets only on the one asking for `mean`.
- NETs and HEADINGs are never annotated.
- Set `SHOW_SCORES false` (`FORMAT` or per `TABLE`) to turn brackets off entirely.

#### Net Promoter Score (`nps`) {#nps}

`nps` adds a signed **NPS** row (−100…+100, no `%`) below the distribution, computed
per banner column over that column's valid base:

```text
NPS = %promoters − %detractors          (passives stay in the base)
```

| Band | Default codes | Role |
|------|---------------|------|
| Promoters  | `9..10` | `+` |
| Passives   | `7..8`  | in the base, contribute 0 |
| Detractors | `0..6`  | `−` |

- **Bands** default to the classic 0–10 NPS. Override per `TABLE` or in `FORMAT` with
  `NPS PROMOTERS lo..hi DETRACTORS lo..hi` (passives are the codes in between; the base
  spans `min(lo)..max(hi)`). The bands are **absolute code ranges**.
- **Decimals** default to **0** (NPS is a whole signed number); `NPS_DECIMALS n`
  overrides (falls back to the umbrella `DECIMALS`).
- **Significance** (`STATS … sig`): NPS is a *difference of two proportions sharing one
  base*, so its variance is the **multinomial** form
  `Var(p̂_P − p̂_D) = [(p_P + p_D) − (p_P − p_D)²] / n` and two banner columns are
  compared with a normal z on `s_j/n_j + s_k/n_k` (`s = (p_P + p_D) − d²`). It honours
  `SIG_TAILS` / `SIG_CORRECTION` / `SIG_DEFF` / `MIN_BASE` / dual-CL and the
  `SIG_COMPARE` topology. Overlapping columns (multi-response banner, or `SIG_COMPARE
  total`) are **skipped** (like the mean test) — NPS letters appear under the
  `segment` / `all` / `prior` topologies over disjoint banner columns.
- Composes as a **`TYPE SUMMARY` measure** (`MEASURE nps "NPS"`) and wave-merges under
  `ADDTAB` (counts add; NPS re-derives over the combined base).

```mrs
TABLE "Likelihood to recommend — NPS"
    STUBS  $recommend                  // the 0–10 question
    BANNER $gender
    STATS  col_pct, n, nps, sig
END TABLE
```

```text
                               Total    Male (A)  Female (B)
... (0–10 distribution rows) ...
  NPS                              0          40         -40
                                               B
```

(Male's NPS +40 is significantly higher than Female's −40 at 95%, so the Male column
carries Female's letter `B`.)

#### Total and Mean Response Counts (`responses`, `mean_responses`) {#responses}

For multi-select / multi-punch questions (a `DERIVE`d list variable, or a `SPREAD`),
these two rows report how many items each respondent selected:

| Stat | Meaning |
|------|---------|
| `responses` | **Total Responses** — sum of every leaf-stub count in the section, per banner column (the total number of items picked by everyone in that column). Unweighted: always a whole number. Weighted: sum of weights (fractional). |
| `mean_responses` | **Mean Responses** — average items selected per respondent, over the column's valid base. Always equals `Σ(leaf col_pct) / 100` — e.g. three brands at 60%/70%/50% col_pct gives Mean Responses `1.80`. |

```mrs
DERIVE @aware LABEL "Brands aware of"
    STUB 1 "Sony"    WHERE $aware_sony = 1
    STUB 2 "Apple"   WHERE $aware_apple = 1
    STUB 3 "Samsung" WHERE $aware_samsung = 1
END DERIVE

TABLE "Brand awareness"
    STUBS  @aware
    BANNER $region
    STATS  col_pct, n, responses, mean_responses, sig
END TABLE
```

```text
                    Total      North      South
Sony                  60%        80%        40%
Apple                 70%        80%        60%
Samsung               50%        40%        60%
BASE                   10          5          5
Total Responses        18          8         10
Mean Responses        1.80       1.60       2.00
                                             B
```

(South's Mean Responses is significantly higher than North's — the `B` flag sits
under South, since South is being compared against North's letter.)

- **Applicable to:** `STUBS`, `DISTRIBUTION`, and `ADD` tables (v1 scope). `LEVEL`
  (stacked), `GRID`, `SUMMARY`, and `TURF` tables are deferred.
- **Decimals:** `responses` uses `COUNT_DECIMALS` (default **0** — unweighted counts
  are always integers; a weighted table typically sets `COUNT_DECIMALS 1` or `2` since
  the weighted sum is fractional). `mean_responses` uses `MEAN_DECIMALS` (default **2**).
- **Labels:** override with `RESPONSES_LABEL 'text'` / `MEAN_RESPONSES_LABEL 'text'` in
  `FORMAT` or per-`TABLE` (defaults: "Total Responses" / "Mean Responses";
  [§9](setup-blocks.md#format)).
- **Significance:** only `mean_responses` is tested (independent-samples Welch t, like
  any other Mean row). `responses` is a supporting count and is never flagged.
- **ADDTAB:** `responses` sums across merged waves; `mean_responses` is re-derived over
  the combined base (both ride `StatAccum`, so the merge is exact).
- **NET / HEADING rows are excluded** from the count — only leaf stubs contribute.
- Works on **single-punch** variables too (each respondent contributes at most 1, so
  `mean_responses` is just the pick-rate — same info as `n`, expressed as an average).

---

## 29. Condition syntax {#conditions}

Conditions appear after `WHERE` in `STUB`, `EDIT`, `KEEP`/`DROP ROWS`, `FILTER`, and
`SCOPE`.

| Form | Syntax | Examples |
|------|--------|----------|
| Simple comparison | `$var OP value` — `OP ∈ = != > >= < <=` | `$AGE_CAT = 2`, `$q1 >= 4`, `$score != 99` |
| Set membership | `$var IN (v1, v2, …)` — an element may be a range `lo..hi`, mixed freely with singles | `$q1 IN (4, 5)`, `$region IN (1, 2, 3)`, `$s IN (1..8, 99)`, `$q1 IN (1..3, 7, 9..10)` |
| Range (inclusive) | `$var BETWEEN lo AND hi` | `$age BETWEEN 25 AND 34` |
| Logical | `cond AND cond`, `cond OR cond`, `NOT cond`, `(cond)` | `$gender = 1 AND $age >= 30` |
| Catch-all | `ALL` — matches every row | `STUB 9 'Everyone' WHERE ALL` |

```mrs
$q1 IN (4, 5) OR $q2 IN (4, 5)
($gender = 1 OR $gender = 2) AND $q1 >= 3
```

Conditions may reference source (`$`) and earlier-defined `@variables`. (Arithmetic
expressions like `$a + $b` are only available inside `COMPUTE`
([§16](data-preparation.md#compute)) — not in conditions, which are comparison-based.)

### Missing values under `NOT` {#not-missing}

A missing value reads as **not matching** wherever it's tested directly — `$brand = 1`
is false for a respondent who never answered `$brand`, and they're correctly excluded
from that stub. `NOT` flips that: **`NOT cond` is true whenever `cond` is not decisively
true**, so a respondent missing on every variable inside a `NOT` satisfies it. This
matters for the standard mutually-exclusive-tiers pattern, where two variables are
answered on a disjoint/routed basis:

```mrs
DERIVE @recency
  STUB 1 'P1W'         WHERE $brand_a = 1 OR $brand_b = 1
  STUB 2 'P1M not P1W' WHERE ($brand_a = 2 OR $brand_b = 2)
                        AND NOT ($brand_a = 1 OR $brand_b = 1)
END DERIVE
```

A respondent who answered `$brand_a = 2` and never saw `$brand_b` at all (it's null for
them, not "answered something else") still satisfies `NOT ($brand_a = 1 OR $brand_b = 1)`
— they didn't use either brand last week, which is exactly what the tier means. `STUB 1`
and `STUB 2` are mutually exclusive and every respondent lands in exactly one (or
neither, if they match neither `WHERE`), so tiers built this way sum correctly to their
own union `NET`.

Where a script genuinely wants "answered, and not X" — excluding respondents who were
never asked at all — say so explicitly:

```mrs
$brand_a ANSWERED AND NOT ($brand_a = 1)
```

The same rule applies to `EXPECT ... WHERE NOT (...)` routing assertions
([§25](health.md#expect)) and to `!=` on a multi-response variable.

---

## 30. Base computation {#base}

The base is the per-column denominator for column percentages:

```text
base_n[col] = count( banner_col_mask AND valid_mask )
```

`valid_mask` = is-not-null **AND** not in a declared `MISSING` code. System missing
(`.`) is always excluded. This holds for a number as a row variable too: a declared code
leaves its base, mean, standard deviation, significance test and NPS row (Tablix 0.10.3
and earlier counted it there). Marks of *user-defined missing* inside an SPSS file are not
applied by themselves: declare the codes with `VARIABLE … MISSING`.

Some steps still carry the raw codes along without the `MISSING` mark, so they are counted
again: `COMPUTE`, `RECODE … INTO`, `AGGREGATE`, and a `STACK` where only a later `MAP` source
declares it (the target takes the first source's mark: declare it on every source).

**Weighted base** — when `WEIGHT` is active, three base rows appear, in this order and with these
labels in every output format ([the same numbers in every format](output.md#same-numbers)):

| Row | Label | Meaning |
|-----|-------|---------|
| `weighted_n` | Base (wtd) | Sum of weights (`BASE_LABEL` renames this first row) |
| `n` | Base (unwtd) | Unweighted count: the respondents |
| `effective_n` | Effective base | Kish effective base: (Σw)² / Σ(w²) |

Without a weight there is one row, **Base**.

**Respondent base** — `BASE respondents` counts unique respondents (by `%RESPID`)
instead of rows. On a non-stacked table it de-duplicates rows. On a stacked (`LEVEL`)
table it is a per-table judgement — right for a respondent-level row on a pooled column,
wrong for an evaluation-level distribution, and invisible in the percentages either way:
see [Choosing the base on a stacked table](tables.md#stacked-base).

---

## 31. Missing values {#missing-values}

MRScript applies a strict **"the script is the authority"** principle — nothing in the
data file is automatically treated as missing.

| Kind | Behaviour |
|------|-----------|
| **System missing** (`.`) | Stored as null; always excluded; never a table row. |
| **User-defined missing** | Real numeric codes (99 = Don't know, 98 = Refused, −1 = N/A) preserved as values. Exclude them by declaring them: `VARIABLE $q1 MISSING 99 END VARIABLE`. Effect: the code's stub is removed and those respondents drop out of the base. |
| **SPSS `.sav` missing ranges** | Intentionally **not** read — declare missing codes in the script (or a `CODEBOOK`), so scripts behave identically across CSV / Triple-S / ASCII / MDD, which have no "missing range" concept. |

A declared `MISSING` code is **never used as a number**: `RECODE`, `COMPUTE`, `AGGREGATE` and `STACK` keep
it missing in their results (see [RECODE](data-preparation.md#14-recode-value-remap),
[AGGREGATE](data-input.md#aggregate) and [STACK](data-preparation.md#stack-missing)).

**A text answer can be missing too.** A text answer that a **codebook file** marks `MISSING`
(`"missing": ["DK"]`) has no row and no banner column, and is out of the base. The text must match
exactly: `dk` and ` DK` are other answers than `DK`. An inline `VARIABLE … MISSING` takes numbers only.

---

## 31a. Run messages: warnings and notes {#run-messages}

A run can say things the tables do not: a stat that was not computed, codes left out of a base, what a `MERGE`
found, a `MISSING` code that was moved. They are **never printed on a table**.

- **One list at the end.** `mrscript run`, `export`, `export-data` and `project run` end with one list of
  warnings. Warnings that differ only by table share one line with the table numbers. Progress lines, timing
  lines and log lines that repeat a listed message are not printed. Set `MRSCRIPT_LOG_LEVEL=INFO` (or a log
  file or JSON logs) to see every log line as before. A run that fails prints the list it found before its
  `error:` line, also when an export file cannot be written.
- **Warnings and notes.** A *warning* is something that may make a figure wrong or missing (nobody found by a
  `MERGE`, an unlabelled code left out of a base). A *note* is information (a `MERGE` that found most people).
- **`audit.json`** holds every warning and note in full (`run_summary.warnings`, `run_summary.notes`).
- **The desktop's Problems panel** lists the warnings, with the notes below them. Notes alone do not open the
  panel. A run's messages stay until you edit the script or run again, also after a very short run.

---

## 32. STATS modes — inherit / override / merge {#stats-modes}

| Mode | Trigger | Behaviour |
|------|---------|-----------|
| **Inherit** | no `STATS` clause | Table uses `FORMAT STATS` exactly (or `CONFIG DEFAULT_STATS`, else `col_pct, n`). |
| **Override** | `STATS …` (without `+`) | Table uses exactly the listed stats; `FORMAT STATS` is replaced. |
| **Merge** | `STATS + …` | `FORMAT STATS` first, then the listed extras appended (no duplicates). |

```mrs
// Override
STATS n, col_pct, sig

// Merge
FORMAT STATS n, col_pct END FORMAT
... STATS + mean, std_dev, median    // → n, col_pct, mean, std_dev, median
```

`STATS_ONLY` may combine with any mode: the stats are computed, but only the summary
rows render.
