# biom5350-seq-tools

Simple sequence utilities for computing base composition from FASTA files.

## Usage

```
python gc_content.py example.fasta
```

## Output

For each sequence in the FASTA file, the script prints its name, length, GC content and AT content (ignoring N and other ambiguous bases), followed by the mean GC% across all sequences.

## Author

Radia Khan. Created for BIOM5350 (Introduction to Bioinformatics), University of Pennsylvania.
