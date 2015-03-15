# Help for `MarkovSequenceGenerator`

```
java -jar MarkovSequenceGenerator-0.1.0.jar -h
usage: MarkovChainGenerator [-h] -f FASTA [-nr NRANDOM] [-l LENGTH] [-o OUTPUT]
[-n NORDER] [-p PCT_PSEUDOCOUNTS] [--version]

DESCRIPTION
Generate random sequences from input sequence using Markov chain model

EXAMPLE:


OUTPUT:


optional arguments:
  -h, --help             show this help message and exit
  -f FASTA, --fasta FASTA
                         Input fasta file to generate sequences from. Can be
                         gzipped.
  -nr NRANDOM, --nrandom NRANDOM
                         Number of chains to generate. *Each* sequence in fasta
                         input will be randomized this many times (default: 1)
  -l LENGTH, --length LENGTH
                         Lenght of each random sequence. Default to length of
                         input sequence (default: -1)
  -o OUTPUT, --output OUTPUT
                         Output file. Use - to stdout (default: -)
  -n NORDER, --norder NORDER
                         Order of the Markov model. Must be greater than 0.
                         (default: 1)
  -p PCT_PSEUDOCOUNTS, --pct_pseudocounts PCT_PSEUDOCOUNTS
                         If the input sequence does not contain all the possible
                         kmers,add the  missing  ones  at  this percentage of
                         the total counts. E.g. -p 0.1 makes all the missing
                         kmers to sum up to no more than 10% of the total actual
                         counts. Setting to zero might terminate the chain with
                         an error. (default: 0.1)
  --version, -v
```

# Example 

Shuffle sequence `simple` 5 times using 2nd order Markov chain.
```
>simple
AAAAAAAAAAAAAAAAAAACCCCCCCCCCCCCCCCCCTTTTTTTTTTTTA
ACACACACACACACACCCCCCCCCCCCCCCTATATATATATATATATATA
```
Output:

```
java -jar ~/Tritume/MarkovSequenceGenerator.jar -f test_data/test_sequences.fa -nr 5
>simple:1
ATATATATATATATTTTTCACACACACACACACACCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCTTTTTTTTCACACACAAACAAAAAAAACACACTCT
>simple:2
CCCCTTTTTCTCACACACACCCCCCCCCACACATATATATATATATACACCCCCCCCCCCCCCCCCCCCCACACACCCCCCCCCCCCCCCCCCCCCCCCC
>simple:3
TATATACACACAAAAAACACACACACCCCTTTATTTTTCTTTTTTTTTTTTTTTTTTTATTTTTTTTTTTTTTTTTTTTTCCCCCCCCCCCCCCCCAAAC
>simple:4
AAATATATATCTTCACACACCACACACACACACACAAAAAAACAAAAAAAAAACAAAAAAAATCCCCCCCCCCCCCCCCCCCCCCCCCCCCTTTTTTTTT
>simple:5
TTTTTTATAAACACACACTTTTTCACCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCACACACACATAAAAAAAAAAAAAATATAT
```