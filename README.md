# Racon

Racon polishes contigs or corrects reads from overlapping sequences and their alignments.

Racon is developed by the [Racon project](https://github.com/lbcb-sci/racon). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `racon` · `1.5.0-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/racon/1.5.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/racon) and [GHCR](https://github.com/taffish/racon/pkgs/container/racon).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

Racon 1.5.0 provides the CPU executable `racon` for consensus polishing and read correction. Overlap generation requires a separate aligner. This build omits CUDA support and the optional `racon_wrapper` script.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install racon 1.5.0-r1
```

## Quick Start

Use reads in `reads.fq`, contigs in `contigs.fa` and their matching read-to-contig mappings in `overlaps.paf`.

```sh
taf-racon-v1.5.0-r1 racon -t 8 reads.fq overlaps.paf contigs.fa > polished.fa
```

Check `polished.fa` for the polished FASTA records.

## Usage

### Upstream Repository

The user-facing historical repository `isovic/racon` states that it is no
longer officially maintained and points to `lbcb-sci/racon` as the current
official repository. This TAFFISH app therefore tracks `lbcb-sci/racon` and
uses its `1.5.0` release tag.

### Command Usage

The default upstream command is `racon`:

```sh
taf-racon -- -t 8 reads.fq overlaps.paf contigs.fa > polished.fa
```

Automatic command mode can also run the same binary explicitly:

```sh
taf-racon racon -t 8 reads.fq overlaps.paf contigs.fa > polished.fa
```

For a typical long-read polishing round, generate overlaps with an aligner such
as minimap2 and then pass the original reads, the overlaps, and the target
contigs to Racon:

```sh
minimap2 -x map-ont contigs.fa reads.fq > overlaps.paf
taf-racon racon -t 8 reads.fq overlaps.paf contigs.fa > polished.fa
```

For PacBio HiFi or other data types, choose the minimap2 preset or upstream
aligner appropriate for the reads and assembly. Racon itself does not create
the overlap file.

Core upstream syntax:

```text
racon [options ...] <sequences> <overlaps> <target sequences>
```

Common options:

```text
-t, --threads <int>             number of threads
-u, --include-unpolished        output unpolished target sequences too
-f, --fragment-correction       read correction mode
-w, --window-length <int>       POA window length
-q, --quality-threshold <float> window quality threshold
-e, --error-threshold <float>   overlap error threshold
--no-trimming                   disable consensus trimming
```

Input files may be gzip-compressed, as supported by upstream Racon.

### TAFFISH help

```sh
taf-racon-v1.5.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/racon/1.5.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Racon accepts FASTA or FASTQ for both the reads and the target sequences. The matching overlaps can be in MHAP, PAF or SAM format. Polished FASTA records go to standard output.

## Technical Details

Release: [v1.5.0-r1](https://github.com/taffish/racon/tree/v1.5.0-r1) · [Package manifest](https://github.com/taffish/racon/blob/79417892d5bb320e01fc6cdddab7a47ea26eff32/taffish.toml) · Image: `ghcr.io/taffish/racon:1.5.0-r1`

<details>
<summary>Package overview</summary>

`taf-racon` packages Racon `1.5.0`, a fast consensus module for polishing
contigs or correcting reads from sequence-to-sequence overlaps.

Racon takes three inputs:

- reads or sequences used for correction in FASTA/FASTQ format
- overlaps or alignments in MHAP, PAF, or SAM format
- target contigs or target sequences in FASTA/FASTQ format

It writes polished FASTA records to standard output.

</details>

<details>
<summary>Package Identity</summary>

- name: `racon`
- command: `taf-racon`
- TAFFISH version: `1.5.0-r1`
- kind: `tool`
- container: `ghcr.io/taffish/racon:1.5.0-r1`
- native platforms: `linux/amd64`, `linux/arm64`
- upstream: Racon `1.5.0`
- upstream source: `https://github.com/lbcb-sci/racon.git`
- upstream tag commit: `a2cfcac281d312a73912a97d6d960404f516c389`
- upstream license: MIT
- TAFFISH app license: Apache-2.0

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install racon
```

Then run:

```sh
taf-racon --help
taf-racon -- --help
taf-racon racon --version
```

</details>

<details>
<summary>Packaged Runtime</summary>

This image builds Racon from the official `lbcb-sci/racon` `1.5.0` Git tag
using the upstream CMake build. The build disables tests, wrapper, and CUDA, and
lets CMake fetch the fixed upstream library dependencies declared by Racon
itself.

Packaged:

- `racon` CPU binary
- upstream README and MIT license
- small upstream test fixture data used only for smoke validation

Not packaged:

- CUDA-enabled Racon build
- optional upstream `racon_wrapper` Python script and its extra `rampler`
  runtime behavior
- aligners such as minimap2
- project assemblies, reads, overlaps, or polishing workflows

The core command-line Racon functionality is exposed directly. The optional
wrapper script is documented upstream as a convenience layer for subsampling
and chunking large datasets; users can reproduce those operations explicitly
with separate tools or flows.

</details>

<details>
<summary>Validation</summary>

The smoke checks cover:

- `racon --version` reporting `1.5.0`
- upstream help text
- dynamic linkage to zlib
- a tiny real polishing run on upstream fixture FASTQ/PAF/FASTA data

Smoke tests are intentionally small and offline. They verify the container,
runtime dependencies, and a minimal positive execution path; they do not
benchmark Racon or validate polishing quality on a real genome assembly.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Citation

Vaser R, Sović I, Nagarajan N, Šikić M. Fast and accurate de novo genome
assembly from noisy long reads. Genome Research. 2017.
DOI: `10.1101/gr.214270.116`; PMID: `28100585`.

### Upstream

- homepage: <https://github.com/lbcb-sci/racon>
- releases: <https://github.com/lbcb-sci/racon/releases>
- current release: <https://github.com/lbcb-sci/racon/releases/tag/1.5.0>
- historical repository: <https://github.com/isovic/racon>

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
