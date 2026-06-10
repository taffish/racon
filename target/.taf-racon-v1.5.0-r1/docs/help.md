taf-racon 1.5.0-r1

Racon 1.5.0 CPU runtime for contig polishing and read error correction from
FASTA/FASTQ sequences plus MHAP, PAF, or SAM overlaps.

Usage:
  taf-racon [TAF-APP-OPTION]
  taf-racon -- [OPTION-LEADING-RACON-ARGS...]
  taf-racon racon [RACON-ARGS...]

Wrapper options:
  --help, --version, --compile, and -- are handled by TAFFISH.

Default upstream command:
  taf-racon -- --help
  taf-racon -- --version
  taf-racon -- -t 4 reads.fq overlaps.paf contigs.fa > polished.fa

Command mode:
  taf-racon racon --help
  taf-racon racon --version
  taf-racon racon -t 4 reads.fq overlaps.paf contigs.fa > polished.fa

Common workflows:
  Long-read contig polishing after minimap2:
    minimap2 -x map-ont contigs.fa reads.fq > overlaps.paf
    taf-racon racon -t 8 reads.fq overlaps.paf contigs.fa > polished.fa

  Short-read or accurate-read polishing:
    align reads to contigs with an appropriate mapper and provide SAM or PAF
    to racon with the original reads and target contigs.

  Read error correction:
    use -f, --fragment-correction with dual/self read overlaps.

Core upstream arguments:
  racon [options ...] <sequences> <overlaps> <target sequences>

  <sequences>         FASTA/FASTQ reads used for correction; gzip is supported.
  <overlaps>          MHAP, PAF, or SAM overlaps between reads and targets.
  <target sequences>  FASTA/FASTQ contigs or reads to be corrected.

Common options:
  -t, --threads <int>             number of threads
  -u, --include-unpolished        keep unpolished target sequences
  -f, --fragment-correction       read correction mode
  -w, --window-length <int>       POA window length
  -q, --quality-threshold <float> window quality threshold
  -e, --error-threshold <float>   overlap error threshold
  --no-trimming                   disable consensus trimming

Packaged commands:
  racon

Platform:
  Built from source for linux/amd64 and linux/arm64. This package is a CPU
  build and does not enable upstream CUDA support.

Boundaries:
  The original isovic/racon repository is no longer the maintained upstream;
  this app tracks the current official lbcb-sci/racon repository.
  Racon does not generate overlaps itself. Pair it with an aligner such as
  minimap2 and pass the resulting PAF or SAM to racon.
  CUDA acceleration is not packaged. The optional upstream racon_wrapper script
  is also not packaged because the core TAFFISH app exposes the primary racon
  binary and avoids extra wrapper dependencies.
  Smoke tests use small upstream fixture data and do not validate biological
  polishing quality on real assemblies.

Upstream:
  homepage: https://github.com/lbcb-sci/racon
  docs:     https://github.com/lbcb-sci/racon#readme
  release:  https://github.com/lbcb-sci/racon/releases/tag/1.5.0
