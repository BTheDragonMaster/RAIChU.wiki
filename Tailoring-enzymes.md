In modular systems, tailoring enzymes perform reactions after the inline modifications after the growing NRP/PK chain is released from the assembly line (so also after cyclization by a TE/TD domain). In RiPPs, they are performed before cyclization and also before the proteolytic cleavage, a way around this is to use the PROTEASE or MACROLACTAMFORMATION tailoring enzymes instead of the proteolytic cleavage or cyclization steps. In terpenes, they are performed after the macrocyclization.

***
| # | Tailoring Enzyme | Reaction performed | Atoms required | Substrate |
| --- | --- | --- | --- | --- |
| **Group transfer reactions** |  |  |  |  |
| 1 | METHYLTRANSFERASE | Methylation | Atom to add methyl group to | None |
| 2 | C_METHYLTRANSFERASE | Methylation | Carbon atom to add methyl group to | None |
| 3 | N_METHYLTRANSFERASE | Methylation | Nitrogen atom to add methyl group to  | None |
| 4 | O_METHYLTRANSFERASE | Methylation | Oxygen atom to add methyl group to  | None |
| 5 | HYDROXYLASE | Hydroxylation | Atom to add hydroxy group to | None |
| 6 | EPOXIDASE | Epoxidation of a double bond | Both atoms of the double bond that is epoxidised | None |
| 7 | PRENYLTRANSFERASE | Prenylation | Atom to add prenyl group to | Name of prenyl group ("DIMETHYLALLYL", "3_METHYL_1_BUTENYL", "GERANYL", "FARNESYL", "GERANYLGERANYL", "SQUALENE" OR "PHYTOENE")|
| 8 | ACETYLTRANSFERASE | Acetylation | Atom to add acetyl group to | None |
| 9 | ACYLTRANSFERASE | Acylation | Atom to add acyl group to | SMILES string of the substrate to add, with the first atom being the one to be directly bound to the natural product (e.g. C(=O)CCCCCCCC\C=C/CC) |
| 10 | AMINOTRANSFERASE | Transamination of a keto group | Oxygen of the keto group | None |
| 11 | HALOGENASE | Halogenation | Atom to add halogen to | Halogen atom |
| **Oxidoreduction** |  |  |  |  |
| 12 | DOUBLE_BOND_REDUCTASE | Reduction of double bond | Both atoms of the double bond that is reduced | None |
| 13 | DOUBLE_BOND_ISOMERASE | Isomerization of double bond | Both atoms of the double bond that is existing at the beginning + both atoms of the new double bond | None |
| 14 | DEHYDROGENASE | Formation of double bond | Both atoms of the bond that is oxidized | None |
| 15 | KETO_REDUCTION | Reduction of keto group | Oxygen of the keto group | None |
| 16 | ALCOHOL_DEHYDROGENASE | Oxidation of hydroxy group to keto group | Oxygen of the hydroxy group | None |
| **Elimination** |  |  |  |  |
| 17 | PEPTIDASE | Peptide bond cleavage | Carbon and nitrogen atom of the bond | None |
| 18 | PROTEASE | Protein cleavage | Carbon and nitrogen atom of the bond | None |
| 19 | MONOAMINE_OXIDASE | Deamination | Nitrogen of the amine group to be removed | None |
| 20 | DEHYDRATASE | Dehydration | Carbon with hydroxy group + carbon next to first carbon to remove hydrogen from | None |
| 21 | THREONINE_SERINE_DEHYDRATASE | Dehydration of threonine or serine | Oxygen atom of the threonine/serine | None |
| 22 | DECARBOXYLASE | Decarboxylation | Carbon atom of the carboxyl group to be removed | None |
| 23 | SPLICEASE | Removal of a part of the structure between two atoms (as in spliceotides) | Atoms of both sides of the removed site (the last atoms on both sides to remain) | None |
| 24 | ARGINASE | Arginine cleavage to L-ornithine | Secondary nitrogen of arginine | None |
| **Cyclization** |  |  |  |  |
| 25 | OXIDATIVE_BOND_SYNTHASE | Oxidative bond formation | Atoms to form bond between (need to possess each at least one hydrogen) | None |
| 26 | MACROLACTAM_SYNTHETASE | Macrolactam formation between carboxy group and N-terminus | Hydroxy oxygen atom of the carboxy group | None |
| 27 | CYCLODEHYDRASE | Cyclodehydration of serine, threonine, or cysteine | Sulfur or oxygen atom of the sidechain in serine, threonine, or cysteine | None |
| 28 | LANTHIPEPTIDE_CYCLASE | Lanthipeptide cyclization | Sulfur of cysteine or beta carbon of dehydratased serine/threonine (for carbon bridge) + beta carbon of dehydratased serine/threonine | None |
| 29 | LANTHIONINE_SYNTHETASE | Lanthionine formation | Sulfur of cysteine or beta carbon of serine/threonine (for carbon bridge) + beta carbon of serine/threonine | None |
| 30 | THIOPEPTIDE_CYCLASE |  Formation of nitrogen-containing six-membered ring in thiopeptides | Beta carbon of dehydratased serine/threonine for which the upstream amino acid **is not** used in the 6 membered ring + Beta carbon of dehydratased serine/threonine for which the upstream amino acid **is** used in the 6 membered ring | None |
| **Epimerization** |  |  |  |
| 31 | AMINO_ACID_EPIMERASE | Amino acid epimerization | Alpha carbon of the amino acid to be epimerased 
| None |
| **Bond breakage** |  |  |  |
| 33 | HYDROLASE | Hydrolysis of bond | Both atoms of the bond to be hydrolysed | None |
| 33 | REDUCTIVE_LYASE | Reductive bond breakage | Both atoms of the bond to be lysed | None |