# Part 2 · Data input

## 5. SOURCE {#source}

```mrs
SOURCE [name] "file" [AS fmt] [DATA "companion"] [CODEBOOK "book"] [SCHEMA "layout"]
       [MAP $var (old -> new) ...]
```

Declares a data file. A script may declare one `SOURCE` (the common case) or several
named `SOURCE`s combined with `APPEND` / `JOIN` (see [§7](#append--join)).

### Clauses

| Clause | Meaning |
|--------|---------|
| `name` | Optional dataset name (an unquoted identifier). Required only when more than one `SOURCE` is declared, so `APPEND` / `JOIN` can refer to each file by name. |
| `AS fmt` | Force the loader format instead of detecting it from the file extension (see table below). |
| `DATA "file"` | Companion data file for split formats (Triple-S / MDD-DDF), where metadata and case data live in separate files. |
| `CODEBOOK "file"` | Sidecar metadata file (JSON) supplying labels, value labels, missing codes, types, and scores for code-only data. Applied first; inline `VARIABLE` blocks ([§10](setup-blocks.md#variable)) then override it (inline wins). |
| `SCHEMA "file"` | Fixed-width column layout file for the `ascii` format. |
| `LABEL "text"` | Display label for this source (used in wave/source tagging). Defaults to the source's name. Only meaningful with `APPEND … AS @var` ([§7](#append--join)). |
| `CODE n` | Integer tag for this source (used in wave/source tagging). Defaults to sequential numbering starting at 1. Only meaningful with `APPEND … AS @var` ([§7](#append--join)). |
| `MAP $var (old -> new) …` | Moves this file's answer codes for one question into the codeframe the other files use, before the files are combined. Only for a file that is combined with `APPEND` or `JOIN`; see [When the waves label an answer differently](#source-map). |

### Formats

| `fmt` | Format | Status |
|-------|--------|--------|
| `spss` | SPSS `.sav` | **implemented** |
| `csv` | comma-separated | **implemented** |
| `triple_s` | Triple-S XML + data file | **implemented** |
| `ascii` | fixed-width + JSON schema | **implemented** |
| `mdd` | Dimensions `.mdd`/`.ddf` | deferred (convert-first strategy) |

> `mdd` is registered but its reader is not yet built — using it raises a clear
> error. The planned approach is convert-first: export from Dimensions / SurveyToGo
> to Parquet + codebook JSON, then load via the existing path.

**Format detection** is by file extension (`.sav`→`spss`, `.csv`→`csv`,
`.sss`→`triple_s`, `.mdd`→`mdd`) unless `AS` overrides it. ASCII has no standard
extension — always use `AS ascii SCHEMA "layout.json"`.

### Examples

```mrs
SOURCE 'C:\Projects\Toothpaste\data.sav'                        // SPSS, auto-detected
SOURCE 'data/survey.csv'                                         // CSV, auto-detected
SOURCE "raw/codes.csv" CODEBOOK "meta/book.json"                 // coded CSV + codebook
SOURCE "data.txt" AS csv                                         // force CSV on a .txt file
SOURCE "survey.sss" AS triple_s DATA "survey.dat"                // Triple-S (fixed-width data)
SOURCE "survey.sss" AS triple_s DATA "survey.csv"                // Triple-S (CSV data)
SOURCE "raw.dat"    AS ascii SCHEMA "layout.json"                // fixed-width ASCII + schema
```

!!! note "Notes"

    - Source variable names come from the file's column names.
    - SPSS variable labels and value labels load automatically as defaults; all are
      overridable in `VARIABLE` blocks ([§10](setup-blocks.md#variable)) or a `CODEBOOK`.
    - SPSS missing-range metadata is **not** auto-applied — declare missing codes in
      the script ([§31](reference-details.md#missing-values)) so scripts behave
      identically across formats.
    - Triple-S `missing="true"` codes in the SSS are similarly not auto-applied.
    - The CLI flag `--data FILE` overrides the `SOURCE` path for single-source
      scripts (see [§23](output.md#cli)).

### Where Tablix keeps its caches {#caches}

To start faster the next time, Tablix saves copies of what it read. It keeps them all in one place: a
`.tablix\cache` folder beside the **script**. It never writes beside your data, so the data can sit in a
folder that must not change, or in one you cannot write to.

| What is saved | Where, inside `.tablix\cache` |
|---|---|
| A fast-reload copy of a `.sav` or Triple-S file | `data\<file name>-<8 characters>\` |
| A repaired copy of a `.sav` whose multi-answer sets Tablix must fix before it can read the file | the same folder |
| The combined result of `APPEND` / `JOIN` ([§7](#append--join)) | `combined\` |

Each data file gets its own folder. The 8 characters come from the file's full path, so two files called
`data.sav` in two folders never share a copy.

For example, a tracker script in `Tables\` that combines two waves kept in `Data\`:

```text
Data\                          <- nothing is written here
    wave1.sav
    wave2.sav
Tables\
    tracker.mrs                <- SOURCE '..\Data\wave1.sav' ... APPEND
    .tablix\cache\
        data\wave1.sav-3f9a1c2e\cache.v2.parquet   (+ cache.v2.md5)
        data\wave2.sav-8b07d4a1\cache.v2.parquet   (+ cache.v2.md5)
        combined\<key>.combined.v1.parquet          (+ .store.json)
```

A `.sav` that needs repair also gets `mrsetfix-<hash>.sav` or `nomrset-<hash>.sav` in its folder (the hash
is of the data in the file); a Triple-S file gets `tss.cache.parquet`.

- Before a copy is used, Tablix checks it against its file. Replace the file (for example, a new download
  under the same name) and Tablix reads the new file.
- A run with no script uses your own cache folder, `%LOCALAPPDATA%\Tablix\cache`, with the same layout. This
  covers the desktop Data tab, the Script Builder, `mrscript diff` without `--script`, and a script not yet
  saved. Set the `TABLIX_CACHE_DIR` environment variable to use another folder.
- If the cache folder cannot be written (for example, the script's folder is read-only), the run goes on
  without the copies; it is only slower. A `.sav` that needs the repaired copy is read *through* that copy,
  so it gets one in your own cache folder instead, or, if that cannot be written either, in a temporary
  folder that is removed when Tablix closes.
- You can delete a `.tablix` folder at any time. The next run builds again what it needs (the caches, and the
  `.mrs` made from a `.mrst`). Nothing removes old copies by itself yet.
- Tablix 0.10.8 and older kept these copies in a `.tablix` folder beside the **data**. Tablix no longer reads
  them. You can delete those folders by hand.

---

## 5a. Triple-S format {#triple-s}

Triple-S (`.sss` + companion data file) is the standard interchange format for survey
data. Tablix parses the XML metadata file and the companion data file (fixed-width or
CSV). Both Triple-S v1.1 and v2.0/2.0.1 are supported.

### Variable type mapping

| SSS type | DataFrame column | Tablix type |
|----------|-----------------|-------------|
| `single` | one coded column | `single_punch` (if has values) or `numeric` |
| `multiple` | N binary columns `{name}_{code}` | `multi_binary` per column |
| `quantity` | one numeric column | `numeric` |
| `character` | one text column | `open_end` |
| `logical` | treated as `single` | `single_punch` or `numeric` |

**Multiple-response variables** are expanded into N individual `0`/`1` columns — one
per code — named `{variable}_{code}` (e.g. `media_1`, `media_2`, `media_3`). A
`VariableGroup` named after the SSS variable links all the columns.

### Data file auto-detection

Tablix detects the data format by extension:

- Extension `.csv` or `.tsv` → **CSV path**: columns matched by SSS variable order,
  `multiple` variables expanded to N consecutive columns.
- Any other extension → **fixed-width path**: character positions sliced by the `<position
  start="N" finish="M"/>` element.

### Example

```mrs
SOURCE "survey.sss" AS triple_s DATA "survey.dat"
%RESPID = $resp_id

VARIABLE $gender MISSING 9 END VARIABLE

TABLE "Gender × Region"
    STUBS  $gender
    BANNER $region
    STATS  n, col_pct, sig
END TABLE

// Multiple-response channels — each binary column tabulates independently:
TABLE "Media reach"
    STUBS $media_1, $media_2, $media_3
    STATS n, col_pct
END TABLE
```

### Fast-reload cache

On first load Tablix saves the data as a Parquet copy (`tss.cache.parquet`, with an `.md5` checksum file)
in the script's cache folder (see [Where Tablix keeps its caches](#caches)). Later loads read the copy, for a
fast start. The copy is used only while neither the data file nor the `.sss` has changed (Tablix compares
the MD5 of both). The SSS metadata is read again on each load (it is fast), so labels always come from the
current `.sss`.

### Missing codes

Codes marked `missing="true"` in the SSS are loaded raw and visible in the data — not
automatically excluded. Declare them in the script so behaviour is explicit and
portable:

```mrs
VARIABLE $gender
    MISSING 9   // "Not stated" flagged in the SSS
END VARIABLE
```

---

## 5b. ASCII fixed-width format {#ascii}

Load a fixed-width data file (`.dat`) with a JSON schema describing the column layout.
The schema is supplied as `SCHEMA "layout.json"` on the `SOURCE` clause.

### Schema format

```json
{
  "columns": [
    {"name": "resp_id",  "start": 1,  "width": 5},
    {"name": "gender",   "start": 6,  "width": 1,
     "label": "Gender",
     "values": {"1": "Male", "2": "Female"}},
    {"name": "score",    "start": 7,  "width": 5, "decimals": 2,
     "label": "Score (0.00–99.99)"},
    {"name": "age",      "start": 12, "width": 3, "label": "Age"}
  ]
}
```

**Column spec fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Column name (becomes the `$` source variable). |
| `start` | Yes | 1-indexed character start position. |
| `width` | Yes | Number of characters to read. |
| `label` | No | Variable label (defaults to `name`). |
| `decimals` | No | Implied decimal places — raw integer divided by 10^d (e.g. `decimals=2`, raw `"04525"` → `45.25`). Default `0`. |
| `values` | No | Value-label dict, string keys → string labels. Columns with value labels become `single_punch`. |
| `missing` | No | List of integer missing codes. Loaded raw — not auto-applied (declare via `VARIABLE … MISSING`). |

**Positions** are 1-indexed and inclusive. A blank field (all spaces) becomes `null`.

### Type detection

| Column shape | Detected type |
|---|---|
| Has `values` dict | `single_punch` |
| String / text content | `open_end` |
| Only `0` / `1` values | `multi_binary` |
| Any other numeric | `numeric` |

Decimal columns (`decimals > 0`) are always `numeric` (float).

### Example

```mrs
SOURCE "raw.dat" AS ascii SCHEMA "layout.json"
%RESPID = $resp_id

VARIABLE $gender MISSING 9 END VARIABLE

TABLE "Gender breakdown"
    STUBS  $gender
    STATS  n, col_pct
END TABLE
```

### The codebook JSON format

Used by `CODEBOOK` and by the codebook written by `EXPORT DATA` ([§22](output.md#export-data)):

```json
{
  "variables": {
    "$gender": {"label": "Gender", "type": "single_punch",
                "values": {"1": "Male", "2": "Female"}},
    "$q1":     {"label": "Satisfaction",
                "values": {"1": "Low", "5": "High"},
                "missing": [99], "scores": {"1": 1, "5": 5}}
  }
}
```

---

## 6. %RESPID — canonical respondent key {#respid}

```mrs
%RESPID = $source_var
```

Binds the reserved constant `%RESPID` to the variable that uniquely identifies a
respondent. One declaration per script; the variable must exist and not be
open-ended text.

**Effects**

- Enables `BASE respondents` on a **non-stacked** table — counts de-duplicate by the
  real respondent key (useful when raw data has multiple rows per respondent).
  Without `%RESPID`, `BASE respondents` on a non-stacked table is a validation error.
- On a `STACK`ed (`LEVEL`) table, unique-respondent counts follow the true
  respondent across exposures, instead of a positional index.
- Is the key used by `JOIN … ON %RESPID` ([§7](#append--join)).

`%RESPID` is **optional**. A job that tabulates without it still runs, but emits a
non-fatal advisory.

```mrs
SOURCE 'survey.sav'
%RESPID = $respondent_id
```

---

## 7. APPEND / JOIN (combining multiple files) {#append--join}

Declare several **named** `SOURCE`s, then combine them with exactly one `APPEND` or
`JOIN` into a single working dataset. Everything downstream (transforms, tables,
export) is unchanged — it just sees one combined dataset.

### APPEND — stack rows (waves / more respondents)

```mrs
APPEND name1, name2 [, name3 ...] [AS @var]
```

Concatenates the rows of the named datasets, unioning columns (a column missing from
one file is null-filled there). Variable metadata is merged. Where the files disagree on what an
answer is called, or on its score, the run stops and says so (see
[When the waves label an answer differently](#source-map)).

**Files read by different loaders stack cleanly.** The same number is not stored the same way by
every format: a fixed-width (`ascii`) file reads whole-number codes as integers, an SPSS file reads
them as decimals, and a column that is empty in one file has no type at all. `APPEND` treats those
as the same data:

| Same-named column in the sources | Result |
|---|---|
| integers and decimals | one decimal column (integers only stay integers) |
| a column with no answers in one source: a question not asked in that wave, a text nobody wrote | it does not count: the column takes its type from the other sources. If no source has an answer, a source with value labels decides, else one that stores numbers, in any order of the files |
| a source with column headings and no rows | adds nobody; the run says so |
| unlabelled column that looks 0/1 in one source and numeric in another | one `numeric` variable |
| numbers in one source, text in another | **error** naming the column and both sources; numbers are never turned into text |
| a labelled (`single_punch`) column against a plain number column | **error** naming both types, as before |

```mrs
// history stored as a fixed-width file, the new wave as an SPSS export
SOURCE hist 'waves_1_to_5.asc' AS ascii SCHEMA 'layout.json'
SOURCE new  'wave6.sav'
APPEND hist, new
TABLE 'Spend by wave' DISTRIBUTION $amount BANNER $wave END TABLE
```

A blank column that has value labels (from an SPSS file or a codebook) is not a guess: it still has to be the
same kind of variable as in the other sources.

A **text column without value labels** gets one row for every text found in any of the files, so a
text that only a later file holds is not left in the base without a row. A text that a codebook
marks `MISSING` has no row and no banner column (see [Missing values](reference-details.md#missing-values)).

!!! note "Combined files are cached, and the cache follows every file it read"
    A combined result (`APPEND` or `JOIN`) is saved in the script's cache folder (`.tablix\cache\combined`,
    see [Where Tablix keeps its caches](#caches)), so the next run starts faster. The saved copy is used only while **nothing it was built from has changed**: every
    data file, layout (`SCHEMA`), `CODEBOOK` and sheet, the `SOURCE` names, `AS`, every `MAP`, the labels the
    script gives in `VARIABLE` blocks, the `JOIN` column and the Tablix version. Edit any of them and the files are read again. Something Tablix cannot copy exactly is
    never cached. A cache that cannot be written does not stop the run. The first run after you upgrade
    Tablix is slower, because older copies are not read again.

Each source may include optional `LABEL "text"` (display label, defaults to the source's
name) and `CODE n` (integer tag, defaults to sequential numbering starting at 1).
When the `APPEND` ends with `AS @var`, it produces a ready-to-use `single_punch` categorical
variable with one stub per source — ideal for tagging rows by their source wave, market,
or respondent pool. Omitting `AS @var` preserves the original behavior (no tag column).

```mrs
SOURCE w1 'wave1.sav'  LABEL 'January'   CODE 1
SOURCE w2 'wave2.sav'  LABEL 'February'  CODE 2
APPEND w1, w2 AS @wave
TABLE 'Gender (both waves)' STUBS $gender BANNER @wave END TABLE
```

### When the waves label an answer differently {#source-map}

Waves of one questionnaire do not always keep the same answer codes. `APPEND` compares the
answer lists of the files and **stops** when they disagree. It names every column and code
at once, and it never guesses. There are two kinds of disagreement:

- **One code, two labels.** Code 1 is "A" in wave 1 and "D" in wave 2.
- **One label, two codes.** "B" is code 2 in waves 1 and 2, and code 4 in wave 3. Without this
  check the table would show "B" twice, once per code, and nothing would warn you.

A file that holds one label on two codes itself, such as two "Other" codes, is left alone. So is a
label on codes that are all `MISSING` (in the files, or in a `VARIABLE` block of the script). A
`MISSING` code that shares its label with a counted code in another file is a stop.

To fix it, write a `MAP` on the `SOURCE` line of the file that differs. It moves that file's codes
into the codeframe the other files use, before they are combined:

```mrs
SOURCE w1 'wave1.sav'
SOURCE w2 'wave2.sav'  MAP $Q1 (1 -> 101)
SOURCE w3 'wave3.sav'  MAP $Q1 (1 -> 101) (4 -> 2)
APPEND w1, w2, w3 AS @wave
TABLE 'Q1 by wave' STUBS $Q1 BANNER @wave END TABLE
```

Here "A" (code 1 in wave 1) and "D" (code 1 in waves 2 and 3) are different answers, so "D" moves to
code 101. Wave 3 also calls "B" code 4, so that moves back to code 2.

| Rule | |
|---|---|
| Form | `MAP $var (old -> new) (old, old -> new) …`. Several old codes may go to one new code. A `MAP` for a second question is a second `MAP`. |
| New codes | You write them. Use a number nobody uses yet; 101 and up is a good habit. |
| One pass | The old codes are read once, so `(1 -> 4) (4 -> 1)` swaps the two. Nothing chains. |
| What moves | The answer's label and its `MISSING`, `STATS_EXCLUDE` and `SCORE` marks move with the code. |
| Codes you do not name | They keep their value. |
| After the maps | Every code must have one label, and every label one code, across the files. If not, the run stops again and says which. |
| Two codes into one | If this file gives them different labels or marks, the run stops. If you mean it, give the new code one label in a `VARIABLE` block (`VALUE 2 "B"`). |
| Row order | Rows print in code order, as for any question. |
| What it applies to | A single-answer or scale question (a column of whole-number codes). Not a multi-select, text, a column with decimal codes (1.5), or the `%RESPID` or `JOIN` key column. |
| One file only | A `MAP` on a file that is not combined is an error: use `RECODE … INTO` on the data. |

The run says what each `MAP` moved and how many people it touched (a note, never on a table). A code
in a `MAP` that is in neither the file's data nor its labels is reported as a possible typo and moves
nobody. A code that one file marks `MISSING` and another counts is `MISSING` in the combined file;
the run says so in a note. With a
`JOIN`, a `MAP` on the added file is a plain recode of that file's column before the join.

!!! tip "Many waves"
    In a `.mrst` script, one `MAP` per wave can be written once with `#for` and `#if` on the wave name.

### JOIN — add columns (profiling / more variables)

```mrs
JOIN left WITH right ON %RESPID|$keyvar [TYPE left|inner] [IGNORE_CASE]
```

Matches rows of the two datasets on a key column and adds the right file's non-key
columns. The key is `%RESPID` (requires a `%RESPID` declaration) or an explicit
`$variable` present in both files. `TYPE` is `left` (default — keep all left rows) or
`inner` (matched rows only; the rows keep the order of the data). `IGNORE_CASE` ignores
capitals in a text key (see [How keys match](#key-matching)). Every `JOIN` also
[says what it found](#match-report).

A non-key column present in **both** files is an error: rename, drop, or recode one
side first (only the key may be shared).

```mrs
SOURCE main 'respondents.sav'
SOURCE prof 'demographics.sav'
%RESPID = $respondent_id
JOIN main WITH prof ON %RESPID
TABLE 'Income (from profile file)' STUBS $income END TABLE
```

!!! note "Rules"

    - When more than one `SOURCE` is declared, each must be named and exactly one
      `APPEND`/`JOIN` must reference them.
    - One combine operation per script (chained append-then-join is not yet
      supported).

### MERGE — join an auxiliary file onto the working frame, in script order {#merge}

```mrs
MERGE "file" [AS fmt] [SHEET "s"] ON %RESPID|$key
             [KEY "filecol"] [PREFIX name] [TYPE left|inner] [IGNORE_CASE]
```

Unlike `APPEND`/`JOIN` (a one-time assembly step, done once before any cleaning),
`MERGE` is a **data-preparation statement** — it runs **in script order**, wherever
you write it (after `%RESPID`, after cleaning, anywhere), and it is **chainable**:
write as many `MERGE` statements as you need, e.g. to pull in several sheets of an
open-end coding workbook one at a time. The file is read through the same loader
registry as `SOURCE` (any format: csv / parquet / excel / sav), then left-joined onto
the current working data on the respondent key.

| Clause | Meaning |
|--------|---------|
| `ON %RESPID\|$key` | Join key on the **working frame** (needs a `%RESPID` declaration, or an existing `$var`). |
| `KEY "filecol"` | The matching column's name **inside the file being merged**, when it differs from the working-frame key. |
| `PREFIX name` | Prefix every added column with `name_` — essential when several merged files/sheets share column names (e.g. `Code1..Code10` across coding sheets). Referenced later as `$name_Code1`. |
| `TYPE` | `left` (default — keep every working-frame row; non-matches get blanks) or `inner` (matched rows only; the rows keep the order of the data). |
| `IGNORE_CASE` | Ignore capitals when the key is text (`ab12` finds `AB12`). Spaces around a text key are always ignored. |

The join key's data type is coerced to match the working frame's automatically (an
Excel key read as text/float still matches an integer id). A merged column that
clashes with an existing one, with no `PREFIX`, is an error.

**A merged `.sav` keeps its labels.** The column's title, answer labels, missing codes, scores and
`STATS_EXCLUDE` codes come with it (also under `PREFIX`), so its codes are tabulated as answers and are
not averaged as numbers. A plain CSV or Excel column is read as before. A merged `.xlsx` sheet whose
heading row holds the **same heading twice** stops the run and names the sheet, the heading and the
columns: rename one of them in the file.

!!! warning "A repeated key stops the run (`MERGE` and `JOIN`)"
    If the added file holds a key **more than once** for a value that is in the data, the join would add a row for
    each repeat, so counts and bases would grow. The run stops:

    ```text
    MERGE "coding.xlsx": the key %RESPID is in that file more than once for 2 values that are in the data
    (for example 1, 3). The join would add a row for each repeat, so counts and bases would grow. Make the key
    unique in that file. (line 3)
    ```

    A repeat that matches nobody, and rows with an empty key, add nothing and are ignored. If you want one row per
    visit or purchase, prepare that file as the `SOURCE` itself, or keep one row per person in the added file
    before using it.

```mrs
SOURCE "survey.sav"
%RESPID = $SbjNum
MERGE "coding.xlsx" SHEET "Q4a_likes" ON %RESPID PREFIX q4a
SPREAD @likes FROM $q4a_Code1, $q4a_Code2, $q4a_Code3
TABLE "Likes" STUBS @likes END TABLE
```

### How keys match (`MERGE` and `JOIN`) {#key-matching}

One rule serves both statements. The data keeps its own spelling; Tablix matches on a copy.

| Key in the file | Rule |
|---|---|
| Number with decimals (`1.7`) | Never cut: `1.7` does **not** match `1`. |
| Text | Spaces before and after are ignored. Capitals count, unless the line ends with `IGNORE_CASE`. |
| Blank key | Matches nothing (two blank keys do not match each other). |
| Text key in one file, number key in the other | Matched as `MERGE` always did (the key is read as the data's type); `JOIN` no longer stops with a raw error. |

Rows of the added file that become **one key only through these rules** (`ab12` and `AB12` with
`IGNORE_CASE`, or a text with and without spaces around it) are kept once when they are otherwise the same.
When they differ in other columns the run stops and shows the spellings, so you choose which row is right. An
exact repeat, or `5` and `05` against a number key, stops as described above.

### What a `MERGE` or `JOIN` found {#match-report}

Every `MERGE` and `JOIN` adds one line to the run's messages: how many rows (or respondents, when the key is
`%RESPID`) were found and not found, up to three examples of the keys not found, how many rows have a blank
key, how many rows of the added file match nobody, and how many more `IGNORE_CASE` would find.

```text
MERGE "coding.xlsx": 118 of 120 respondents found in the file; 2 not found (for example "A104", "A117");
3 rows of the file match nobody. With IGNORE_CASE 1 more would be found.
```

It is a **warning** when nobody is found, or when both sides have rows left over (the keys are probably spelt
differently). Otherwise it is a **note**: a coding sheet that covers only some respondents, or a lookup list
with spare rows, is normal. Nothing is ever printed on a table. A `JOIN` read from the combined-file cache says
the same.

**Which one should I use?** Two waves of the *same* questionnaire, stacked → `APPEND`.
A one-time profiling file for the same respondents, needed at the top of the script →
`JOIN`. An open-end coding sheet (or several) you want to pull in at whatever point
makes sense, possibly more than once → `MERGE`.

## 7a. AGGREGATE — roll exposure/diary rows up to respondent level {#aggregate}

Survey data is sometimes held at the **exposure / diary / transaction level** — one
row per item bought, per media contact, per shopping trip — when the analysis unit is
the **respondent**. `AGGREGATE` collapses that file to **one row per respondent**, in
script, so the whole load → roll-up → tabulate loop stays in one replayable script.
(It is the inverse of `STACK`, which goes wide→long.)

```mrs
AGGREGATE TO respondent
    BY     $respondent_id        // grouping key (a $var; usually the %RESPID var)
    COLUMN $spend   SUM          // total spend per respondent
    COLUMN $trips   COUNT        // number of non-null rows (trips) per respondent
    COLUMN $brand   FIRST        // the first row's brand per respondent
    COLUMN $rating  MEAN         // mean rating
    COLUMN $rating  MIN          // lowest rating
    COLUMN $rating  MAX          // highest rating
END AGGREGATE
```

The block groups the working frame by the `BY` key and builds one **output column**
per `COLUMN` directive. It runs **in script order**, in the same pass as `EDIT` /
`RECODE` / `COMPUTE` ([Part 4](data-preparation.md)), so everything downstream
(`%RESPID`, `DERIVE`, `TABLE`, `EXPORT DATA`) sees the rolled-up frame.

### Aggregate functions

| Function | Result | Output type |
|----------|--------|-------------|
| `SUM`   | sum of the column over the group | `numeric` |
| `COUNT` | count of **non-null** values in the group | `numeric` |
| `MEAN`  | arithmetic mean | `numeric` |
| `MIN`   | minimum value | `numeric` |
| `MAX`   | maximum value | `numeric` |
| `FIRST` | the **first** row's value (data order) | **inherited** from the source variable |
| `LAST`  | the **last** row's value (data order) | **inherited** from the source variable |

**`MISSING` codes are skipped.** `SUM`, `COUNT`, `MEAN`, `MIN` and `MAX` read a code declared `MISSING`
(99 = Don't know) as no answer. A `SUM` over missing answers only is blank; over no answer at all it is
still 0. `FIRST` and `LAST` keep the answer and its `MISSING` mark. Codes marked `STATS_EXCLUDE` are
skipped by `SUM`, `MEAN`, `MIN` and `MAX`; `COUNT` still counts them.

`SUM`/`COUNT`/`MEAN`/`MIN`/`MAX` produce a plain `numeric` column (value labels are
dropped). `FIRST`/`LAST` keep one value per group and **inherit the source variable's
type, value labels, stubs, missing codes, and scores** — ideal for metadata that is
constant per respondent but repeated on every exposure row (a brand, a demographic, a
segment).

### Which columns survive

The analyst declares **everything they want**: the `BY` key is kept as-is, and only
the columns named by a `COLUMN` directive are produced. **Any other column is
dropped.** The variable store is rebuilt from just those columns.

### Output column names

An output column takes the **bare source name** (`COLUMN $spend SUM` → `$spend`). When
the **same source variable carries more than one directive**, each output is suffixed
with the function name so they don't clash:

```mrs
COLUMN $rating MEAN    // → $rating_mean
COLUMN $rating MIN     // → $rating_min
COLUMN $rating MAX     // → $rating_max
```

Reference the rolled-up columns by these names downstream.

### Example

```mrs
SOURCE "media_diary.sav"

AGGREGATE TO respondent
    BY     $respondent_id
    COLUMN $minutes  SUM         // total viewing minutes
    COLUMN $channel  FIRST       // first channel watched (keeps its labels)
    COLUMN $rating   MEAN
END AGGREGATE

%RESPID = $respondent_id
TABLE 'Total viewing minutes' DISTRIBUTION $minutes STATS n, mean END TABLE
TABLE 'First channel'         STUBS $channel        STATS col_pct, n END TABLE
```

!!! note "Rules & limits (v1)"

    - The `BY` variable and every `COLUMN` variable must exist in the data; the
      computed output names must be unique and must not collide with the `BY` key
      (all validator-enforced).
    - The `BY` variable should be the respondent key (declare it with `%RESPID`);
      one rollup is one *level* — chained multi-level rollups are not modelled.
    - Because `AGGREGATE` **drops** the un-aggregated columns, a later `TABLE` that
      references a dropped column fails at run time, not at validation (the validator
      is not yet grain-aware). Declare every column you intend to tabulate.
