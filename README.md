<h1 align="center">Annotate MEG/EEG Raw Data from a Table</h1>

<p align="center">
  Adds annotations to raw MEG/EEG data with MNE-Python from a table whose rows can be scoped by subject, session, task, run, tag or dataset, and outputs the annotated raw .fif.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.994"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.994-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Adds annotations to raw MEG/EEG data with MNE-Python from a table whose rows can be scoped by subject, session, task, run, tag or dataset, and outputs the annotated raw .fif.**

Parses a delimited annotation table (one annotation per row: `onset`, `duration`, `description`, optional `channels`, and optional filter columns `subject`, `session`, `task`, `run`, `tag`, `dataset_id`), applies the rows that match the identity of the input, and sets them with `mne.Annotations` and `raw.set_annotations`, appending to or replacing the annotations already in the file. Use it to apply one shared table of bad segments or events across many recordings. It needs a continuous raw `.fif` recording and saves the annotated raw data, an annotation timeline figure, and a `product.json` that lists which rows were applied to the input, any warnings (rows that matched nothing or lie outside the recording) and a table of the final annotations; `strict` turns those warnings into errors. The table of final annotations is limited to the first 200 rows for each of the first 5 inputs, with a warning when it is truncated.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` · `generic/image/png` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 20 GB memory · 1 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.994](https://doi.org/10.25663/brainlife.app.994) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `raw` | `neuro/meeg/mne/raw` | yes | Continuous raw MEG/EEG data to annotate. A single dataset per run on brainlife.io; when run locally, a list of files is also accepted and each is handled independently. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` (tag `annotated`) | Raw data with the annotations from the table added (`raw.fif`; `raw_<n>.fif` per input when several are given locally). |
| `out_figs` | `generic/image/png` | Annotation timeline of each input that has annotations (`annotations.png`; `annotations_<n>.png` when several inputs are given). |

<details>
<summary><b>Parameters</b> (3)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `annotations` | string | `required` | Annotation table as multiline text, or the path to a file containing it; one annotation per row, with a header row. Required columns: `onset` (s from the first sample), `duration` (s), `description`. Optional: `channels` (separated by `;` or `\|`), and filter columns `subject`, `session`, `task`, `run`, `tag`, `dataset_id` restricting the row to matching inputs (wildcards `*` `?` `[12]`, or `re:<regex>`). Rows without filters apply to every input. Delimiter: comma or tab. |
| `mode` | enum | `append` | `append` keeps the annotations already in the file; `replace` discards them (only for inputs that at least one table row applies to). Options: `append`, `replace`. |
| `strict` | boolean | `false` | If `true`, a row that matches no input, or that starts after or runs past the end of a recording, is an error instead of a warning. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.994](https://doi.org/10.25663/brainlife.app.994).
2. Select the input `raw`: a `neuro/meeg/mne/raw` dataset from your project.
3. Paste the annotation table into `annotations`, using the filter columns to say which input each row is for. Optionally set `mode` and `strict`.
4. Press **Execute**.
5. The annotated raw data (`raw.fif`) is saved to your project, and the process page shows the annotation timeline, any warnings and the final annotations of the saved file (from `product.json`; at most 200 rows for each of the first 5 inputs).

To annotate many subjects or runs with one table, create a pipeline rule that runs the App on every matching dataset with the same `annotations` text; the filter columns then decide which rows apply to each dataset.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlifemeeg/mne:1.12.1` named in `main`.

1. Clone the App with its `brainlife_utils` submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/annotate-raw.git
   cd annotate-raw
   ```

2. Create a `config.json` with the input path and the parameters:

   ```bash
   cat > config.json <<'EOF'
   {
       "raw": "/path/to/sub-01_task-example_raw.fif",
       "annotations": "onset,duration,description\n12.5,2,bad_muscle\n40,1,bad_jump",
       "mode": "append",
       "strict": false
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   The annotated data is written to `out_dir/` and the timeline to `out_figs/`, and `product.json` is written to the current directory.

## Configuration Parameters

The input path is the config key `raw` (a raw `.fif` file, or locally a list of files); the other keys are the parameters below. Empty strings are converted to `None` before use, so a blank `mode` behaves as `append` and a blank `strict` as `false`; `annotations` has no default and must be set.

| key | type | default | description |
|---|---|---|---|
| `annotations` | string | `required` | The annotation table as multiline text (see [The Annotation Table](#the-annotation-table)), or the path to a file containing it. |
| `mode` | enum | `append` | `append` keeps the annotations already in the file; `replace` discards them. In both modes, an input that no table row applies to is saved unchanged. |
| `strict` | boolean | `false` | If `true`, a row that matches no input, or that starts after or runs past the end of a recording, is an error instead of a warning. |

## The Annotation Table

A delimited table with a **header row**. The delimiter is a tab if the header contains one, otherwise a comma. Blank lines and lines starting with `#` are ignored. Cells containing the delimiter must be quoted (`"..."`).

| column | required | meaning |
|---|---|---|
| `onset` | yes | start in seconds from the first sample, `>= 0` |
| `duration` | yes | length in seconds, `>= 0` |
| `description` | yes | label, e.g. `bad_muscle` (any text, hyphens included) |
| `channels` | no | channel names separated by `;` or `\|`; blank means all channels. Names must exist in the input |
| `subject`, `session`, `task`, `run` | no | filters on the input's BIDS-style identity |
| `tag` | no | filter on the input's tags: `;`-separated, every entry must match one of the input's tags or datatype tags (case-insensitive) |
| `dataset_id` | no | pins one specific brainlife dataset |

Example:

```
subject, run, tag,  onset, duration, description, channels
,        ,    ,     12.5,  2.0,      bad_muscle,
01,      3,   ,     40,    1.0,      bad_jump,    MEG0113;MEG0112
0*,      ,    rest, 0,     5,        bad_startup,
```

- Row 1 applies to every input.
- Row 2 applies to subject 01, run 3 only, on two channels.
- Row 3 applies to subjects starting with `0` whose tags include `rest`.

### Filter cells

Each filter cell is a wildcard pattern or a regular expression:

- **Wildcards** (default): `*` any characters, `?` one character, `[12]` one of the listed characters. A plain value is an exact match. A blank cell or `*` means any.
- **Regular expression**: start the cell with `re:`, e.g. `re:0[1-3]` or `re:(rest|task)_.*`. It must match the whole value; add `(?i)` for case-insensitive. The prefix is required so that a bare `0*` is never silently read as a regex.

`subject`, `session`, `task` and `run` are compared leniently: a plain value is normalised on both sides (BIDS prefix `sub-`/`ses-`/`task-`/`run-` removed, leading zeros dropped from digit strings), so `1`, `01` and `sub-01` all match subject `01`. Wildcards and regexes are tried against the value as given, with and without the prefix, and without leading zeros.

A row applies to an input only if **every** filled filter matches. Matching is case-sensitive except for `tag`.

### Where an input's identity comes from

1. The brainlife dataset metadata (`subject`, `session`, `run`, ...) and tags, passed to the app in `config.json`.
2. For fields the metadata does not provide, BIDS entities in the file name (`sub-01_ses-meg_task-rest_run-02_meg.fif`). This makes local runs and BIDS-imported data work.
3. If a field a row filters on is unknown for an input, the row is **not** applied to that input, and a warning says so. A filter is never silently satisfied by missing information.

## Local Testing

```bash
# Edit config.json to point "raw" at a raw .fif file, then:
python main.py

# End-to-end tests (synthetic recordings only):
python -m pytest tests
```

## Technical Details

- **Time reference**: `onset` is seconds from the first sample (`mne.Annotations(orig_time=None)`), independent of `meas_date`. Annotations already in the file are converted to the same frame before being combined, so `append` does not shift them.
- **Out-of-range rows**: a row starting after the end of a recording is dropped for it and one running past the end is cut, each with a warning (an error with `strict`).
- **Unmatched rows**: a row matching none of the inputs is reported, which catches typos in filters.
- **Output check**: each saved file is re-read with `mne.io.read_raw_fif` and checked to have lost no annotation before the app exits successfully.

## Limitations

- Raw data only. Epochs inherit annotations from the raw data they are cut from.
- The table is supplied as text in the `annotations` parameter (or as a file path when run locally); it is not a separate brainlife input.

## Pipeline Position

Typically runs on data from a conversion app (`*2mne`) or `mark-bad-raw`, before filtering or epoching.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Annotate MEG/EEG Raw Data from a Table. brainlife.io App. [doi:10.25663/brainlife.app.994](https://doi.org/10.25663/brainlife.app.994)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
