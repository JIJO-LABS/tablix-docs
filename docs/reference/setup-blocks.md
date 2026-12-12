# Part 3 · Setup blocks

## 8. CONFIG {#config}

```mrs
CONFIG
  clause*
END CONFIG
```

Script-wide execution settings. All clauses are optional.

| Clause | Values | Meaning |
|--------|--------|---------|
| `OUTPUT` | `text` \| `excel` | Default output format. `text` (default) = plain-text tables; `excel` = workbook. |
| `SIG_CONFIDENCE` | `<pct> [, <pct>]` | Confidence level(s) in **percent** (not an alpha). One value (default `95`) = a single level. Two values (e.g. `99, 95`) = **dual** testing: letters significant at the higher level are UPPERCASE, those significant only at the lower level are lowercase. Each value must be `50 < pct < 100`. A single `TABLE` can set its own pair with a [`SIG_CONFIDENCE` clause](#sig-confidence-per-table); the table wins. |
| `SIG_CORRECTION` | `none` \| `bonferroni` \| `bh` | Multiple-comparison correction across the column pairs in a comparison group. Default `none` (each pair tested at the raw level, matching Quantum/MRDCL/SPSS). `bonferroni` divides alpha by the number of testable pairs (controls the *family-wise* error rate). `bh` is the **Benjamini–Hochberg** false-discovery-rate step-up (controls the expected share of false positives among the *flagged* pairs — more powerful than Bonferroni when several true differences exist). |
| `SIG_COMPARE` | `segment` \| `all` \| `total` \| `prior` | Which columns are compared. Default `segment`. |
| `SIG_TAILS` | `1` \| `2` | One-tailed (directional) or two-tailed test. Default `2`. `1` uses the one-tailed critical value (more powerful for a directional hypothesis); the "higher than" lettering is preserved. Applies to **both** the proportion z-test and the mean t-test. |
| `SIG_MEAN_TEST` | `exact_t` \| `normal` \| `pooled_t` | The column-**mean** test. Default `exact_t` — the exact Student-t at the Welch–Satterthwaite degrees of freedom (honest even at very small bases). `normal` keeps the older normal (z) approximation (slightly anticonservative for tiny bases). `pooled_t` is the classic **pooled-variance Student t** (df = n₁ + n₂ − 2, the test MRDCL uses); it works with every `SIG_COMPARE` mode. Proportions are always normal. |
| `SIG_DEFF` | `<float ≥ 1.0>` | Design effect — a rough complex-sample (clustered) correction. Default `1.0` (no adjustment). The effective bases handed to the z/t tests are divided by DEFF before the statistic is formed, so the standard error inflates by √DEFF. A single global knob (not per-column). |
| `SIG_PAIRED` | `true` \| `false` | Paired significance for **repeated measures**. Default `false` — every table is tested exactly as before. When `true`, two columns that hold the **same respondents** (a stacked `LEVEL` banner split by product, or the columns of a `TYPE GRID`) are compared with a paired test instead of as independent samples: McNemar's z for proportions, the paired t for means, and their partial-overlap forms when only some respondents are shared. Decided **per column pair**; pairs that share no respondent keep the independent test. Unweighted tables only in this version. `SUPPRESS_STACKED_SIG` / `SUPPRESS_GRID_SIG` still win. See [Worked example — repeated measures](#sig-paired). |
| `SIG_MIN_BASE` | `<n> [EFFECTIVE] [PERCENT_ONLY]` | A minimum base for **significance only** (the table-level `MIN_BASE` also masks the display, so it keeps its meaning). A column below `<n>` is not tested. By default `<n>` is compared with the **unweighted** base; `EFFECTIVE` compares the Kish effective base instead (an unweighted table's effective base is its n); `PERCENT_ONLY` applies the cut to percentage rows only, so Mean, Mean Responses and NPS rows are tested at any base where the statistic exists. Under `SIG_COMPARE total` both the column **and the rest of the sample** must pass. When `SIG_MIN_BASE` is set, `MIN_BASE` no longer gates significance (it still masks the display); when it is not, `MIN_BASE` gates percentage, mean and NPS rows on the unweighted base, as before. The table legend says *"Not tested where the column's or the rest of the sample's [effective] base is under N"*. |
| `SIG_MARKERS` | `letters` \| `plus_minus` | How `SIG_COMPARE total` results are shown. Default `letters`. `plus_minus` prints **`+`** (significantly higher than the rest of the sample) or **`-`** (significantly lower) in the cell and drops the column letters from the headers, the layout MRDCL and Quantum print. It needs `SIG_COMPARE total` and a single `SIG_CONFIDENCE` level (a validation error otherwise), and applies to percentage, Mean, Mean Responses and NPS rows in every output. A table it cannot apply to (a `TYPE GRID`, or one without a Total column) keeps its letters. |
| `WEIGHTED_STD_DEV` | `effective` \| `sum_weights` | The variance behind the **Std Dev** and **Std Error** rows of a *weighted* table. Display only: no significance test ever uses it. `effective` (default): Σw(x−m)² ÷ (Σw − Σw²/Σw). `sum_weights`: Σw(x−m)² ÷ (Σw − 1), the SPSS frequency-weight convention and the one MRDCL prints. Std Error is the std dev ÷ √(Kish effective base) under both. Unweighted tables are unaffected. The table does not say which is used; the audit manifest and the JSONL export record it. |
| `MISSING_TREATMENT` | `exclude` \| `show` | Whether missing-coded respondents are excluded. Default `exclude`. |
| `SUPPRESS_STACKED_SIG` | `true` \| `false` | When `true`, drops significance flags from stacked (`LEVEL`) tables, where repeated exposures are not independent. Default `false` (a non-fatal advisory is emitted when sig is kept on a `LEVEL` table). |
| `SUPPRESS_GRID_SIG` | `true` \| `false` | When `true`, drops significance flags from `GRID` tables, whose columns are the same respondents (paired). Default `false` (sig runs; a non-fatal advisory notes the paired approximation). |
| `SUPPRESS_WAVE_SIG` | `true` \| `false` | When `true`, drops significance flags while `SIG_COMPARE prior` is in effect (use for paired/panel data where the independent-sample prior test does not apply). Default `false` (sig runs; a non-fatal advisory notes the independent-sample assumption). |
| `DEFAULT_STATS` | `stat [, stat …]` | Fallback stats if no `FORMAT STATS` exists. Prefer `FORMAT STATS` ([§9](#format)). |

**`SIG_COMPARE` values**

- `segment` — within each innermost banner group only.
- `all` — round-robin across all non-Total columns (cross-segment).
- `total` — each non-Total column against **the rest of the sample** (the Total minus
  that column). The rest is disjoint from the column, so the two are independent samples
  and the test is exact: a pooled two-proportion z (pooled on the Total's own proportion)
  for percentages, using the rest's own effective base when the table is weighted. (Before
  0.9.0 `total` compared the column with the Total, which counts the column twice; on
  weighted data that approximation drifted from the exact test.) The Total is lettered and
  participates: a column significantly **higher than the rest** carries the Total's letter,
  and a column significantly **lower than the rest** puts its own letter in the Total cell
  (`SIG_MARKERS plus_minus` shows these as `+` and `-`). Mean, Mean Responses and NPS rows
  are tested too. `MIN_BASE` and `SIG_MIN_BASE` check the column **and** the rest. Needs a
  Total column shown.

  On a `BASE respondents` table the column and its rest must add up to the Total. That holds
  when every row has its own respondent id (the usual respondent-level table) and, where ids
  repeat (stacked `LEVEL` tables, long-format data), for every banner column whose
  respondents lie wholly inside or wholly outside it. Any other column keeps the older
  overlap-adjusted column-vs-Total test, which is approximate: a non-fatal advisory
  (`sig_total_rest_unavailable`) names the table and the legend names the columns.
- `prior` — **wave-on-wave**: each column against the one immediately to its left
  (its *prior* column), within each innermost banner segment. The two columns are
  treated as **independent samples** (correct for a fresh-sample tracker;
  approximate for a same-respondent panel — see the worked example).

**Worked example — `SIG_COMPARE prior` (wave-on-wave)**

A four-wave awareness banner, testing each wave against the previous one:

```mrs
CONFIG
  SIG_CONFIDENCE 95
  SIG_COMPARE    prior
END CONFIG

TABLE "Brand awareness by wave"
  STUBS  $brand
  BANNER $wave            // Q1 (A)  Q2 (B)  Q3 (C)  Q4 (D)
  STATS  col_pct, n, sig
END TABLE
```

Columns are lettered `A B C D` after the Total. `prior` tests only the **adjacent**
pairs A↔B, B↔C, C↔D — never A↔C or A↔D. Letters keep their usual "higher than"
meaning, so for a brand whose awareness was 40 % → 55 % → 58 % → 40 %:

| Wave | Cell | Reading |
|------|------|---------|
| Q2 (B) | `55% ` **A** | up significantly **vs Q1** (the rise is flagged on the later wave) |
| Q3 (C) | `58% ` | vs Q2 not significant — no adjacent letter |
| Q3 (C) | `58% ` **D** | Q3 is significantly higher than Q4 — i.e. awareness **fell into Q4** (a fall is flagged on the higher/earlier column) |

Because each wave is a fresh, independent sample the test is exact. If the waves are
the **same panel respondents**, read the flags as approximate (the within-respondent
correlation is ignored) — a non-fatal advisory says so, and `SUPPRESS_WAVE_SIG true`
drops the flags.

```mrs
CONFIG
  OUTPUT          text
  SIG_CONFIDENCE  99, 95
  SIG_COMPARE     total
  SUPPRESS_STACKED_SIG  true
END CONFIG
```

#### One table at its own confidence level {#sig-confidence-per-table}

`CONFIG SIG_CONFIDENCE` is one pair for the whole script. When the tab plan wants one table at a different level
(say a table at 90/80 while every other table stays at 95), put the clause on that table:

```mrs
CONFIG
  SIG_CONFIDENCE 95                         // every table, unless it says otherwise
END CONFIG

TABLE 'Q51. Preference'
  STUBS  $q51
  BANNER $segment
  SIG_CONFIDENCE 90, 80                     // this table only: UPPERCASE 90%, lowercase 80%
  STATS  col_pct, n, sig
END TABLE
```

The table's own value replaces the `CONFIG` one **for that table only**, and it takes the same values as `CONFIG` (one or two
levels, each `50 < pct < 100`, the stricter written first or last). The table's legend names its own levels. The clause works on
every table kind (ordinary, `GRID`, `SUMMARY`, `BREAKS`) and in an `AUTOTAB` block (every generated table gets it). It is a `TABLE`
clause only: `CONFIG` stays the one global place, so `FORMAT SIG_CONFIDENCE` is a syntax error. With `CONFIG SIG_MARKERS plus_minus` a
table may not name two levels (the `+` / `-` cannot show a second one). A table with its own level is recorded in the
[audit manifest](audit-manifest.md) (`run_summary.tables[].sig_confidence`), because the manifest's `config` holds only the `CONFIG` level.

**Worked example — choosing a significance strategy**

The four sig-strategy knobs compose freely. A typical complex-survey setup with a
directional hypothesis, FDR control across many banner columns, the exact small-base
mean test, and a design-effect correction:

```mrs
CONFIG
  SIG_CONFIDENCE  95
  SIG_TAILS       1          // directional: only flag a column that is HIGHER
  SIG_MEAN_TEST   exact_t    // exact Student-t for Mean rows (the default)
  SIG_CORRECTION  bh         // Benjamini–Hochberg FDR across the column pairs
  SIG_DEFF        1.5        // clustered design: inflate the SE by √1.5
END CONFIG

VARIABLE $agree SCORE 1..5 END VARIABLE      // a Mean needs SCORE

TABLE "Agreement by region"
  STUBS  $agree
  BANNER $region        // many columns → FDR (bh) keeps power without false positives
  STATS  col_pct, n, mean, sig
END TABLE
```

What each knob changes for the same data:

- **`SIG_TAILS 1`** halves the p-value — a gap that is borderline two-tailed becomes
  significant one-tailed (the cut drops from `z₀.₀₂₅ = 1.96` to `z₀.₀₅ = 1.645` at 95%).
- **`SIG_MEAN_TEST exact_t`** is *stricter than `normal` at small bases*: a Mean gap
  with only 2 valid respondents per column needs the t-critical 4.30 (df 2), not the
  z-critical 1.96 — so the default no longer over-flags tiny cells.
- **`SIG_CORRECTION bh`** sits between `none` (most flags) and `bonferroni` (fewest):
  it rejects every pair whose p-value clears the Benjamini–Hochberg step-up line.
- **`SIG_DEFF 1.5`** scales every test statistic by `1/√1.5 ≈ 0.816`, so fewer cells
  clear the threshold — the rough correction for a clustered/multi-stage sample.

The text-renderer legend names whichever strategy is active (e.g. *"One-tailed
(directional) test."*, *"Benjamini–Hochberg FDR control applied (per comparison
group)."*, *"Design effect DEFF = 1.5 applied (effective bases deflated)."*).

<a id="sig-vs-rest"></a>**Worked example — MRDCL / Quantum-style column-vs-rest testing**

MRDCL's significance setting `f=SHG0/SIG1/SLA95/MCT30` tests every banner column against the
rest of the sample, prints `+` and `-`, uses a pooled-variance t for means, applies the
minimum base of 30 to the effective base for percentages only, and prints a standard
deviation that divides by Σw − 1. `SIG_COMPARE total` with four options reproduces it:

```mrs
CONFIG
  SIG_CONFIDENCE    95
  SIG_COMPARE       total          // each column vs the rest of the sample
  SIG_MEAN_TEST     pooled_t       // pooled-variance Student t, df = n1 + n2 - 2
  SIG_MIN_BASE      30 EFFECTIVE PERCENT_ONLY   // % rows; column and rest need 30 effective
  SIG_MARKERS       plus_minus     // + / - in the cells, no letters in the headers
  WEIGHTED_STD_DEV  sum_weights    // Std Dev / Std Error divide by sum of weights - 1
END CONFIG

VARIABLE $liking SCORE 1..5 END VARIABLE     // a Mean needs SCORE

TABLE "Overall liking"
  STUBS  $liking
  BANNER $gender, $age_band
  WEIGHT $wgt
  STATS  n, col_pct, mean, std_dev, std_error, sig
END TABLE
```

Leave `MIN_BASE` out of this setup: with `SIG_MIN_BASE` set, `SIG_MIN_BASE` alone decides who
is tested. What each option changes:

- **`SIG_COMPARE total`** tests a column against everyone else instead of against a Total
  that contains it, so a column that is a weighting cell (a quota or SEC band, whose weights
  differ from the rest's) is no longer over- or under-flagged.
- **`SIG_MEAN_TEST pooled_t`** pools the two variances. With very unequal bases or variances
  it gives a different verdict from the default Welch test, and it is the one MRDCL prints.
- **The minimum is inclusive and forgives rounding.** A column whose effective base is
  exactly the minimum is tested: 30 equal weights give a Kish base of 29.999999999999993 in
  floating point, and Tablix compares with a relative slack of 1e-9 so that column is not
  dropped (MRDCL tests it). A base a real fraction below the minimum is still not tested.
- **`SIG_MIN_BASE 30 EFFECTIVE PERCENT_ONLY`** withholds a percentage verdict when the
  column's or the rest's *effective* base is under 30, and still tests the Mean and NPS rows
  of a small column.
- **`SIG_MARKERS plus_minus`** shows the verdict as `+` or `-` in every output (text, HTML,
  Excel, CSV, PowerPoint, JSONL, Markdown). The legend reads *"+ / -: significantly higher /
  lower than the rest of the sample (Total minus the column), 95% confidence."*
- **`WEIGHTED_STD_DEV sum_weights`** changes only the Std Dev and Std Error rows.

Run against an MRDCL run of a weighted 20-table tracker with 73 banner columns, this setup
reproduced every base, count, percentage, mean, standard deviation, standard error and all
10,944 `+` / `-` markers of each of two samples. Scripts that do not set these options are
unchanged, except that a `SIG_COMPARE total` script now gets the exact column-vs-rest test.

<a id="sig-paired"></a>**Worked example — repeated measures (`SIG_PAIRED`)**

In a sequential monadic test every respondent rates **both** products, so the Product A
and Product B columns hold the *same people*. Tested as independent samples (the
default) their letters are wrong in both directions: a preference grid is flagged about
three times too often (the two "prefer" flags move against each other), and positively
correlated ratings of the two products miss real differences. `SIG_PAIRED true` tests each
pair of columns with the test that fits the respondents the two columns share:

```mrs
CONFIG
  SIG_CONFIDENCE  95, 68
  SIG_COMPARE     segment
  SIG_PAIRED      true
END CONFIG

BANNER MAINB
  @PROD BY @SEG_TOTAL, @PROD BY @SEG_USER, @PROD BY @SEG_1ST
END BANNER

TABLE "Overall liking" LEVEL @EXP
  STUBS  @Q1_T          // its STACK MAP line carries the SCOREs (for the Mean)
  BANNER MAINB
  STATS  n, col_pct, mean, sig
END TABLE
```

| Column pair | Who is in both columns | Test used |
|-------------|------------------------|-----------|
| Product A vs B inside *All respondents*, *User*, *City* | every respondent tasted both products | proportions: **McNemar's z**; means: **paired t** (df = n − 1) |
| the same pair when some answers are missing | most respondents, not all | proportions: **overlap-paired z**; means: **partially-overlapping t** |
| Product A vs B inside *1st exposure only* | nobody (each respondent was first on one product only) | pooled z / Welch t, exactly as before |

Rules:

- **Pairing is decided per column pair**, from the respondents the two columns share. On a
  stacked (`LEVEL`) table that is the same `%RESPID` on different rows; on a `TYPE GRID` it
  is the same frame row. Respondent-level banner tables are not affected: a shared
  respondent already carries the same answer into both columns there.
- A column in which one respondent appears **twice** (a Total column, an unsplit product
  column) cannot be paired. Its pairs stay on the independent test and keep the
  "approximate" caveat.
- `SIG_TAILS`, dual confidence levels, `SIG_DEFF` and `MIN_BASE` work as before
  (`SIG_DEFF` deflates the shared-respondent counts together with the bases).
  `SIG_CORRECTION` counts **every pair of columns in a comparison group** as one comparison,
  whether it was tested paired or independent, and also a pair whose statistic is undefined
  (both cells empty, say), which counts with p = 1.
- **Unweighted tables only in this version.** Weighted tables, NPS and response-count rows,
  `DISTRIBUTION` / `ADD` sections and a `GRID` on `BASE respondents` keep the independent
  test, and a non-fatal advisory names them (`paired_sig_weighted_fallback`,
  `paired_sig_unsupported_fallback`, `paired_sig_rows_fallback`).
- `SIG_COMPARE prior` on panel waves is not paired yet.

What changes: only letters. Numbers, bases and rows are identical with the knob on, and with
it off every output is byte-identical to earlier versions. Expect preference grids to
**lose** letters and stacked rating tables to **gain** them; both are corrections.

What you see: every renderer replaces the "approximate" note **only where the paired test
ran**, for example *"Paired test (McNemar z / paired t) used for 5 column pairs measured on
the same respondents. 1 column pair shares no respondents and uses the independent test
(independent z / Welch t), which is exact for it."* A table with pairs that could not be
paired keeps the old caveat, scoped to those pairs. The AI-ready `.jsonl` table record gains
`significance.paired` (see [output](output.md)) and `audit.json` records `sig_paired` when
the knob is set.

Cost: each comparison group tests all of its column pairs, and the paired test looks up the
respondents each pair shares. A standard four-band deck runs about 1.2× slower with the knob
on and a `GRID` with 30 breaks about 1.3×; a single comparison group of 60 columns about
1.8× and of 240 columns about 4×. Nest the banner (`@A BY @B`) so that groups stay small,
as the `wide_sig_clique` advisory already suggests. With the knob off there is no change.

The tests are McNemar's z without continuity correction, generalised to partial overlap,
and the partially-overlapping-samples t of Derrick, Russ, Toher & White (2017), which is the
paired t when everyone is shared and Welch's t when no one is.

---

## 9. FORMAT (script-wide display defaults) {#format}

```mrs
FORMAT
  clause*
END FORMAT
```

Default display settings inherited by every `TABLE`. Any clause may be overridden at
the table level ([§17](tables.md)). One `FORMAT` block per script.

| Clause | Meaning |
|--------|---------|
| `STATS stat [, …]` | Default stats for all tables ([§28](reference-details.md#stats-values)). |
| `BANNER var [, …]` | Default inline banner (column variables). |
| `BANNER Name` | Default named banner (defined by [§18](tables.md#named-banner)). |
| `WEIGHT $weight_var` | Default weight variable. |
| `BASE_LABEL 'text'` | Rename the base/respondents row. |
| `SIG_ROW_LABEL 'text'` | Label on the dedicated significance-letter row. **Blank by default**; `'Sig indicator'` prints those words. `''` on a table switches a global label off. |
| `BASE_DESCRIPTION 'text'` | Set the `Base: …` identity line for every table (overridable per `TABLE`; both win over `SCOPE LABEL` — see [§19](tables.md#base-description)). |
| `FOOTER 'text'` | Append a line below every table. |
| `THOUSANDS_SEPARATOR true\|false` | Comma-group large counts (e.g. `1,234`). |
| `MIN_BASE n [MASK 'text']` | Mask whole banner columns with base `< n` (mask: `<<`), statistics included ([what is hidden](#hidden-figures)). |
| `CONFIDENTIAL n [MASK 'text']` | Mask each figure with fewer than `n` people behind it (mask: `**`) ([what is hidden](#hidden-figures)). |
| `BLANK_SUPPRESS row\|col\|both\|none` | Hide all-zero rows / zero-base columns within a table. `none` (also written `off`) hides nothing: put it on a **table** to switch a global `row` / `col` / `both` off for that table ([example](tables.md#blank-suppress-none)). |
| `SUPPRESS_EMPTY true\|false` | Drop the **whole** table when it has no data — every column base is 0 in every section. Surviving tables renumber contiguously. Default `false`. |
| `AUTONUMBER true\|false` | Number leaf stub rows (`1. 2. 3. …`). |
| `RANKING ascending\|descending` | Sort stub rows by the **Total** column value — shorthand for `SORT col_pct ASC\|DESC ON TOTAL`. |
| `SORT [col_pct\|n\|row_pct] [ASC\|DESC] [ON $var=code\|TOTAL]` | Sort stub rows by any banner column and stat. Full syntax in [§17 Sorting rows](tables.md#sorting). |
| `SHOW_TOTAL true\|false\|'Label'` | Show/hide/label the leading Total column ([§17](tables.md#total-column)). |
| `SHOW_SCORES true\|false` | Append each leaf stub's contributing score value in brackets, on tables requesting `mean` ([§28](reference-details.md#show-scores)). Default `true`. |
| `SHOW_EFFECTIVE_BASE true\|false` | Print the **Effective base** row under the base rows of a weighted table. Default **`false`** (hidden); it changes the display only, significance is still tested on it. See [the three bases](output.md#same-numbers). |
| `SHOW_BASE true\|false` | Print the base rows of every table. Default **`true`**. `false` leaves them out; no number changes. See [hiding the base rows](output.md#show-base). |
| `PCT_SIGN true\|false` | Append the `%` sign to percentages (default `true`). `false` renders the bare number (`56` not `56%`). Text renderer only. |
| `MAX_COL_WIDTH n` | Text-renderer header-wrap cap per data column. |
| `DECIMALS n` | **Umbrella** decimal places — the fallback for percentages, counts **and** means when the specific directive below is not set. |
| `PCT_DECIMALS n` | Decimal places for percentages only. |
| `COUNT_DECIMALS n` | Decimal places for weighted/fractional counts and bases only. |
| `MEAN_DECIMALS n` | Decimal places for Mean / Std Dev / score-summary rows only. |
| `NPS PROMOTERS lo..hi DETRACTORS lo..hi` | Override the `nps` stat's promoter/detractor bands (default 0–10). |
| `NPS_DECIMALS n` | Decimal places for the NPS row (default 0). |
| `RESPONSES_LABEL 'text'` | Custom label for the `responses` (Total Responses) summary row (default "Total Responses"). |
| `MEAN_RESPONSES_LABEL 'text'` | Custom label for the `mean_responses` (Mean Responses) summary row (default "Mean Responses"). |

!!! info "Decimals resolution order"

    For each aspect: per-row `DECIMALS` ([§11b](data-preparation.md#stub-display-properties))
    wins, then the specific directive, then umbrella `DECIMALS`, then the default
    (pct **0**, count **0**, mean **2**). Integer (unweighted) counts always print
    whole.

```mrs
FORMAT
  STATS               n, col_pct
  BANNER              @ageband, $gender
  BASE_LABEL          'Respondents'
  THOUSANDS_SEPARATOR true
  MIN_BASE            20 MASK 'n<20'
  FOOTER              'Source: Natural Toothpaste Survey, Ipsos India 2025'
END FORMAT
```

### What `MIN_BASE` and `CONFIDENTIAL` hide {#hidden-figures}

Both can be written in `FORMAT` (every table) or on one `TABLE`.

| Rule | What is hidden |
|---|---|
| `MIN_BASE n` | Every count, percentage and statistic in a column whose unweighted base is under `n`: mean, median, quartiles, mode, standard deviation, standard error, sum, `NPS`, Total and Mean Responses. |
| `CONFIDENTIAL n` | A count or percentage of fewer than `n`, and a statistic with fewer than `n` people behind it. A column with many people keeps its mean even when some of its single answers are hidden. |

- The people behind a **statistic** are the respondents who have a value. "Don't know" and other
  excluded answers do not count. One person with several answers (stacked data, `ADD`,
  multi-response) counts once.
- With `ADD` or stacked data, a **count** is still judged by the number of answers.
- `MIN_BASE` reads the table's Base row. On a summary table, a statement that few people answered
  still shows its figures when the column is large.
- A base is never hidden: the **Base** rows and the `MEASURE base` rows of a summary table stay.
- A hidden figure shows the mask and has no significance letters. A shown figure has no letter that
  names a hidden one either: a letter says "higher than that column", and that would say something
  about the hidden column. A mark against the Total or the rest of the sample (`SIG_COMPARE total`,
  `SIG_MARKERS plus_minus`) stays.
- A table made from other tables hides what its sources hide. In a `BANKED_TABLE` each source's columns
  follow that source's own `MIN_BASE` / `CONFIDENTIAL`; when the sources have different rules the banked
  table prints `<<` for every hidden figure. `ADDTAB` uses the strictest rule of the tables it adds,
  read on the added numbers (12 people and 3 people make 15).
- A hidden figure never decides what the table shows: `BLANK_SUPPRESS row` and `SUPPRESS_EMPTY` do not
  look at it, and the `SIG_PAIRED` note leaves out how many column pairs had no differing answers.
- A `MANIP` or `INDEX` figure built on a hidden figure is hidden too. For `INDEX` this includes
  the reference column's figure.
- A figure that does not exist (the standard deviation of one person) stays blank.
- Every output follows: text, HTML, Excel, CSV, JSON Lines, Markdown and PowerPoint.

In this table 40 people live in the North and 3 in the South:

```mrs
VARIABLE $rating
  SCORE 1..5
END VARIABLE

TABLE "Rating by city" STUBS $rating BANNER $city STATS n, col_pct, mean
  MIN_BASE 30
END TABLE
```

```text
                                            city
                                      ----------------
                               Total     North   South

Base                              43        40       3
                             -------   ------- -------

  Very poor [1]                    4         4      <<
                                  9%       10%      <<

  Poor [2]                         6         6      <<
                                 14%       15%      <<

  Fair [3]                        10        10      <<
                                 23%       25%      <<

  Good [4]                        13        12      <<
                                 30%       30%      <<

  Very good [5]                   10         8      <<
                                 23%       20%      <<

  Mean                          3.44      3.35      <<
```

!!! warning "Tablix 0.10.6 and earlier"

    Only counts and percentages were hidden: a small column still printed its mean and other
    statistics. Run such a table again before you pass it on.

---

## 10. VARIABLE (variable metadata overrides) {#variable}

```mrs
VARIABLE $source_var
  clause*
END VARIABLE
```

Overrides metadata for a variable. Useful especially for CSV columns that carry no
labels. All clauses are optional. A sidecar `CODEBOOK` ([§5](data-input.md#source)) is
applied first; inline `VARIABLE` wins on any conflict.

### Which names it can describe {#variable-names}

| Name | Clauses |
|------|---------|
| `$x`, a column of the data | All of them. |
| `$x`, a column added by [`MERGE`](data-preparation.md), or an `AGGREGATE` result with a new name (`spend_sum`) | All of them. |
| `$x`, an `AGGREGATE` result under its source's name (`COLUMN $spend SUM` gives `$spend`) | The block describes the source column. `AGGREGATE` adds the function to its label: `Spend (sum)`. |
| `@x`, a variable the script makes (`COMPUTE`, `RECODE … INTO`, `EDIT … INTO`, `DERIVE`, `SPREAD`, `COMBINE`, `RIM`, a `STACK MAP` target) | `LABEL` only. |

The block takes effect when the step that makes the name runs, wherever you write it,
and it wins over the label the step gave. A later change in place (`RECODE @x`,
`EDIT $x`) is not undone by it.

On an `@` name, codes, value labels, scores and missing codes belong to the step that
makes the variable: write them in the `RECODE` or `DERIVE`.

```mrs
SOURCE "survey.sav"
%RESPID = $id
MERGE "shops.csv" ON %RESPID

VARIABLE $tier                      // a column from the CSV: it has no labels
  LABEL "Shop tier"
  VALUE 1 "Gold"
  VALUE 2 "Silver"
END VARIABLE
VARIABLE @yearly LABEL "Spend per year" END VARIABLE

COMPUTE @yearly = $spend * 12

TABLE "Spend by shop tier"
  STUBS @yearly
  BANNER $tier
  STATS mean
END TABLE
```

!!! note

    Write `VARIABLE` blocks at the top level of the script. A block inside `SCOPE` stops
    the run with its line number: move it above `SCOPE`.

| Clause | Meaning |
|--------|---------|
| `LABEL 'text'` | Display label shown in table headers. |
| `TYPE type_value` | Measurement type (see below). |
| `VALUE code 'label'` | Add / override a value label for one code. Declaring value labels on a numeric column makes it categorical (distributes by stubs instead of the mean/std path). |
| `MISSING code [, …]` | Declare codes as missing — excluded from **rows, base and summary stats together** (the stub is removed). SPSS missing metadata is **not** auto-applied. |
| `STATS_EXCLUDE code [, …]` | Declare codes as non-response **sentinels**: excluded from summary stats **only**. The code keeps its own labelled row with a real count and stays in the base. See below. |
| `SCORE code = value` | Numeric score for a code, used by mean / std summaries. A code you don't score drops out of the mean. A variable with value labels and **no** `SCORE` gets [no mean at all](reference-details.md#mean-needs-score). |
| `SCORE lo..hi` | Shorthand for the **identity** run — `SCORE 1..5` is exactly `SCORE 1 = 1  SCORE 2 = 2  SCORE 3 = 3  SCORE 4 = 4  SCORE 5 = 5`. Use it to put a scale into explicit mode without writing a line per point; a scale that needs *different* point values (reverse scoring, `1 = -100`) still needs the `code = value` form. |

### Answers with no value label {#unlabelled-codes}

A variable that has value labels is tabulated on its **labelled codes only**. An answer
whose code has no label (and is not declared `MISSING`) is not a row and **is not in the
base**. With only the end points of a scale labelled (1 and 5), the 2s, 3s and 4s are
all left out.

The run says so, once per variable, without changing any number:

> `$q1: 7 of 12 answers have a code with no label (2, 3, 4), so they are not in the base
> (Table 1). Add labels for them, declare them MISSING, or use DISTRIBUTION $q1 to show
> every value.`

In a nested table (`STUBS $a BY $b`) and in a `GRID` with `ANSWERED_BASE false` those
answers have no row but **stay in the base**, so the rows do not add up to 100%; the
message says that instead. When a variable is in several tables, the count given is the
largest loss and the message names that table.

It covers `STUBS` (also nested), `ADD`, `GRID` columns and `SUMMARY` statements, within
the table's filter (also a table that `SUPPRESS_EMPTY` then leaves out), and `SPREAD` /
`COMBINE`, whose code list is built from the labels.
`DISTRIBUTION`, `DERIVE` and `SPREAD … CODES` are not reported: they show every value, or
you listed the codes yourself. A code the SPSS file marks as missing is reported too
unless the script declares it `MISSING`, because SPSS missing marks are not read.

### `MISSING` vs `STATS_EXCLUDE` {#missing-vs-stats-exclude}

Both remove a code from the mean; they differ in what else goes with it.

| | Row shown? | In the base? | In mean/std/median? |
|---|---|---|---|
| *(neither clause)* | yes | yes | **yes** |
| `MISSING 998` | no | no | no |
| `STATS_EXCLUDE 998` | **yes** | **yes** | no |

`STATS_EXCLUDE` exists for the common survey-scripting pattern where a numeric-entry
field carries a couple of non-numeric escape-hatch codes (`998` "Do not stock/sell",
`999` "Don't know") instead of being left blank. You want those reported as their own
rows with real counts — which `MISSING` makes impossible — but you do not want them
averaged into a 0-100% mean.

```mrs
VARIABLE $q5a
  LABEL 'Stocking mix %'
  VALUE 998 'Do not stock/sell'
  VALUE 999 "Don't know / Can't say"
  STATS_EXCLUDE 998, 999
END VARIABLE

TABLE 'Q5a stocking mix'
  DISTRIBUTION $q5a
  BANNER $region
  STATS n, col_pct, mean
END TABLE
```

The sentinel rows show their counts and percentages over the **full** base, and the
`Mean` row below is computed over the true numeric values only.

The exclusion is a property of the **variable**, so every summary-stat path for it
honours the clause — `DISTRIBUTION`, a `STUBS` table's scored mean, a
`TYPE numeric` mean/std section, and a stacked (`LEVEL`) target that inherits it. A
code listed in **both** `MISSING` and `STATS_EXCLUDE` is simply fully missing; a code
that is both `SCORE`-d and `STATS_EXCLUDE`-d is excluded (the exclusion wins). A `SCORE` on a code
declared `MISSING` is never used.

**The exclusion travels with copies of the variable:** `RECODE … INTO`, `EDIT … INTO`,
`AGGREGATE … FIRST` / `LAST`, and every source of a `STACK` keep it (an in-place `RECODE` keeps it on the
codes it does not name). A code that a `RECODE` moves, or that `ELSE` takes, is used in means at its new
value, and the run says so. `COMPUTE` and `AGGREGATE` `SUM` / `MEAN` / `MIN` / `MAX` read such a code as no
number; `AGGREGATE … COUNT` still counts it. A column of a `MERGE`d `.sav` brings its `STATS_EXCLUDE` codes with
it, and a written codebook records them.

**Type values**

| Type | Meaning |
|------|---------|
| `single_punch` | One response chosen from a list. |
| `multi_punch` | Multiple responses (stored; renderer awareness limited). |
| `numeric` | Continuous numeric (mean / std path). |
| `open_end` | Free text. |
| `multi_binary` | Binary 0/1 flag columns (auto-detected). |

```mrs
// Labelling a coded CSV column and declaring missing
VARIABLE $q1
  LABEL 'Overall satisfaction'
  VALUE 1 'Strongly disagree'
  VALUE 5 'Strongly agree'
  MISSING 99
END VARIABLE
```

```mrs
// Reverse scoring for a mean — each code needs its own value, so no range here
VARIABLE $S12b
  LABEL 'Brushing frequency'
  SCORE 1 = 5   SCORE 2 = 4   SCORE 3 = 3   SCORE 4 = 2   SCORE 5 = 1
END VARIABLE

// A straight 1-7 agreement scale scores itself — one clause does it
VARIABLE $S14
  LABEL 'Agreement (1 = disagree … 7 = agree)'
  SCORE 1..7
END VARIABLE
```
