# Antimicrobial Resistance Gene Profiling of *Staphylococcus aureus* USA300

Independent bioinformatics project investigating acquired antimicrobial resistance (AMR) determinants in a publicly available methicillin-resistant *Staphylococcus aureus* (MRSA) genome using ResFinder.

## Objective

To identify and characterize acquired antimicrobial resistance determinants in the genome of *S. aureus* USA300, a well-characterized community-associated MRSA lineage, using a genomic epidemiology workflow.

## Data Source

- **Organism:** *Staphylococcus aureus* USA300-ISMMS1
- **Genome assembly:** GCA_000568455.1 (ASM56845v1)
- **Source:** NCBI Genome / NCBI Datasets
- **Format:** Genome assembly FASTA (.fna)

## Methodology

1. Downloaded the complete genome assembly in FASTA format from NCBI Datasets.
2. Submitted the genome to [ResFinder](https://genomicepidemiology.org/), developed by the Center for Genomic Epidemiology, Technical University of Denmark (DTU), for screening against acquired antimicrobial resistance gene classes.
3. Examined the resulting gene hit and phenotype prediction tables.
4. Evaluated sequence identity, reference gene coverage and reported genomic locations.
5. Interpreted the detected resistance determinants according to their associated molecular mechanisms.

**Tools used:** ResFinder (web server), NCBI Datasets.

## Results

Six acquired antimicrobial resistance gene hits were identified, with sequence identities ranging from 98.98% to 100%. Five hits exhibited full reference sequence coverage, whereas ant(6)-Ia exhibited partial coverage of 70.5%.

| Gene | Identity | Coverage | Reported location | Associated resistance |
|---|---:|---:|---|---|
| mecA | 100.00% | 100.0% | Chromosome | Beta-lactams |
| blaZ | 100.00% | 100.0% | Plasmid pUSA01-ISMMS | Penicillins |
| aph(3')-III | 100.00% | 100.0% | Plasmid pUSA01-ISMMS | Aminoglycosides |
| ant(6)-Ia | 99.69% | 70.5% | Plasmid pUSA01-ISMMS | Streptomycin (putative) |
| msr(A) | 98.98% | 100.0% | Plasmid pUSA01-ISMMS | Macrolides and streptogramin B |
| mph(C) | 100.00% | 100.0% | Plasmid pUSA01-ISMMS | Selected macrolides |

The resistance associations represent genomic predictions rather than experimentally confirmed susceptibility profiles.

The partial coverage of ant(6)-Ia warrants further sequence examination to determine whether the detected region represents an intact and potentially functional resistance gene.

The erythromycin/telithromycin phenotype association for mph(C) was reported as unpublished in the ResFinder output. Therefore, this specific phenotype association should be interpreted cautiously despite the high-confidence sequence match.

## Biological Interpretation

- **mecA:** Encodes an alternative penicillin-binding protein, PBP2a, which exhibits reduced affinity for many beta-lactam antibiotics. Its detection supports the genotypic classification of the strain as MRSA.

- **blaZ:** Encodes a beta-lactamase that hydrolyzes the beta-lactam ring of susceptible penicillins, providing an additional resistance mechanism.

- **aph(3')-III:** Encodes an aminoglycoside phosphotransferase that modifies susceptible aminoglycoside antibiotics through phosphorylation.

- **ant(6)-Ia:** Encodes an aminoglycoside nucleotidyltransferase associated with streptomycin resistance. However, incomplete reference sequence coverage limits conclusions regarding its functional integrity.

- **msr(A):** Encodes an ATP-binding cassette F (ABC-F) family protein associated with ribosomal protection against susceptible antibiotics, rather than conventional membrane-mediated drug efflux.

- **mph(C):** Encodes a macrolide phosphotransferase associated with enzymatic modification and inactivation of susceptible macrolide antibiotics.

Five of the six gene hits were reported on plasmid pUSA01-ISMMS, while mecA was reported on the chromosome. Plasmid-associated resistance determinants are epidemiologically relevant because mobile genetic elements can contribute to the dissemination of antimicrobial resistance through horizontal gene transfer. However, plasmid localization alone does not establish transferability.

The co-occurrence of msr(A) and mph(C) indicates the presence of distinct genetic mechanisms potentially contributing to macrolide resistance.

## Limitations

- Sequence-based detection identifies potential resistance determinants but does not establish experimentally confirmed antimicrobial resistance.
- Gene expression, regulatory mechanisms and gene integrity may influence the actual resistance phenotype.
- The partial ant(6)-Ia sequence match requires additional investigation.
- Resistance-associated chromosomal point mutations were not investigated in this analysis. Consequently, the results represent a partial characterization of the overall resistance profile.
- The reported plasmid locations require independent confirmation against genome assembly annotations.
- ResFinder software version, database version and screening thresholds should be documented to improve reproducibility.
- This analysis was restricted to a single publicly available genome and was conducted as an independent bioinformatics skills-development project rather than a novel epidemiological investigation.

## Skills Demonstrated

- Bacterial genome retrieval from NCBI Datasets
- FASTA sequence handling
- Web-based antimicrobial resistance gene screening using ResFinder
- Interpretation of sequence identity and reference gene coverage
- Interpretation of genotype-based resistance predictions
- Biological interpretation of antibiotic resistance mechanisms
- Understanding of plasmid-associated resistance determinants
- Scientific documentation and critical evaluation of computational results

## References

1. Zankari E, Hasman H, Cosentino S, et al. Identification of acquired antimicrobial resistance genes. *Journal of Antimicrobial Chemotherapy*. 2012;67(11):2640–2644. https://doi.org/10.1093/jac/dks261

2. NCBI Genome Assembly: GCA_000568455.1 (ASM56845v1). https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_000568455.1/

3. ResFinder, Center for Genomic Epidemiology, Technical University of Denmark. https://genomicepidemiology.org/
