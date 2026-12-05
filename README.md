# HBB Variants in ClinVar

Summarizes the HBB gene's variants in ClinVar and checks how ClinVar classifies the two variants from my undergraduate β-thalassemia thesis.

## Method
- Downloaded the ClinVar variant table for HBB (tabular format, 5 December 2026)
- Loaded and cleaned it with pandas, keeping records that list HBB as a gene
- Counted variants by type, molecular consequence and germline classification
- Looked up my two thesis variants in the table

## Results
- 1,974 ClinVar records list HBB, of which 1,542 are single-nucleotide variants
- Among single-nucleotide variants, the most common classifications are Likely benign (754) and Uncertain significance (266); 119 are Pathogenic
- c.92G>C (p.Arg31Thr) is classified Pathogenic in ClinVar
- c.26_27insG is listed in ClinVar as c.27dup (p.Ser10fs) and is classified Pathogenic

## Tools
Python, pandas, matplotlib, Google Colab

## Notebook
`ClinVar_HBB_analysis.ipynb`

## Note
'This code was generated with assistance from Claude AI'
