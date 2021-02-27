```getSequence``` method is used for getting sub-sequence string out of a sequence. First parameter is for selecting sequence. Second parameter is starting position of reading (excludes line-feed characters, sequence has only nucleotide symbols). Third parameter is length of read. 


```cpp
FastaGeneIndexer cache("./data/yersinia_pestis_genomic.fna");
std::cout << cache.getDescriptor(3) << std::endl;

// getting 100 nucleotide symbols from fourth(index=3) sequence, starting at its 101th (index=100) symbol
std::cout << cache.getSequence(3,100,100) << std::endl;
```

output:

```
NC_003132.1 Yersinia pestis CO92 plasmid pPCP1, complete sequence
GACAGTTATGGAAATTAAAATCCTGCACAAGCAGGGAATGAGTAGCCGGGCGATTGCCAGAGAACTGGGGATCTCCCGCAATACCGTTAAACGTTATTTG
```