# Sequence Analysis

Biological sequences — DNA, RNA, and protein — are the foundation of bioinformatics. This chapter covers how to represent, manipulate, and analyze them computationally.

---

## Topics

- Representing biological sequences in Python
- Complement, reverse complement, and transcription
- GC content and nucleotide frequency
- Open reading frame (ORF) detection
- Pairwise sequence alignment (Needleman-Wunsch, Smith-Waterman)
- Substitution matrices (BLOSUM, PAM)

---

## Representing DNA Sequences

A DNA sequence is a string over the alphabet `{A, T, G, C}`. In Python, we can work with sequences as simple strings or use BioPython's `Seq` object for richer functionality.

```python
from Bio.Seq import Seq

# Create a sequence
dna = Seq("ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG")

# Basic operations
print(f"Length: {len(dna)}")
print(f"Complement: {dna.complement()}")
print(f"Reverse complement: {dna.reverse_complement()}")
print(f"Transcription (DNA -> mRNA): {dna.transcribe()}")
print(f"Translation: {dna.translate()}")
```

### GC Content

GC content is the proportion of bases that are guanine (G) or cytosine (C). It's a basic but important metric — GC content affects melting temperature, gene density, and structural stability.

\[
\text{GC content} = \frac{|G| + |C|}{|A| + |T| + |G| + |C|}
\]

```python
from Bio.SeqUtils import gc_fraction

def gc_content(sequence: str) -> float:
    """Calculate GC content of a DNA sequence."""
    sequence = sequence.upper()
    g = sequence.count("G")
    c = sequence.count("C")
    return (g + c) / len(sequence)

# Using BioPython
dna = Seq("ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG")
print(f"GC content: {gc_fraction(dna):.2%}")
```

---

## Worked Exercises

### Exercise 1: Reverse Complement

!!! question "Problem"
    Given the DNA sequence `5'-AATGGCCTAG-3'`, find the reverse complement.

??? success "Solution"
    **Step 1:** Find the complement (A<->T, G<->C):

    ```
    Original:   5'-AATGGCCTAG-3'
    Complement: 3'-TTACCGGATC-5'
    ```

    **Step 2:** Reverse the complement to get the 5'->3' direction:

    ```
    Reverse complement: 5'-CTAGGCCATT-3'
    ```

    **Verify with code:**

    ```python
    from Bio.Seq import Seq

    dna = Seq("AATGGCCTAG")
    print(dna.reverse_complement())  # CTAGGCCATT
    ```

### Exercise 2: GC Content Calculation

!!! question "Problem"
    Calculate the GC content of `ATGCGATCGATCGATCG`. What does this suggest about the melting temperature?

??? success "Solution"
    Count bases:

    - A: 3, T: 4, G: 5, C: 5

    \[
    \text{GC content} = \frac{5 + 5}{3 + 4 + 5 + 5} = \frac{10}{17} \approx 58.8\%
    \]

    A GC content of ~59% is moderately high. Since G-C base pairs form three hydrogen bonds (vs. two for A-T), higher GC content leads to higher melting temperature. This sequence would have a relatively high \(T_m\).

    ```python
    seq = "ATGCGATCGATCGATCG"
    gc = (seq.count("G") + seq.count("C")) / len(seq)
    print(f"GC content: {gc:.1%}")  # 58.8%
    ```

---

## Practice Problems

!!! abstract "Problems"
    1. Write a function that finds all open reading frames (ORFs) in a DNA sequence. An ORF starts with `ATG` and ends with a stop codon (`TAA`, `TAG`, or `TGA`).
    2. Given two DNA sequences, compute the Hamming distance (number of positions where the bases differ).
    3. Write a function that computes nucleotide frequency and plots it as a bar chart using matplotlib.

---

## References

- Alberts et al., *Molecular Biology of the Cell*, Chapter 1
- Mount, *Bioinformatics: Sequence and Genome Analysis*, Chapter 3
