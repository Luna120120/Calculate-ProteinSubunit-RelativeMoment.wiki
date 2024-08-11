### Required input: --- for each subunit   
(1) The .csv file contain the subtracted ASA values of each residues in the PDB amino acid sequence  
(2) A .txt file contain the UniPort sequence  
--- This file can be named as **uniport_seq.txt** by default  
--- if working on different chains, it can be refilled with different UniPort sequences

---

### Part 1: prepare data 
**1.1** Input (extract) the data of "PDB index", "amino acid code", and "ASA value" of each residue in chain from the .csv file
   > e.g. Extract data from file 5w3f_A-AB.csv for PDB model 5w3f, chain A, in two-subunit complex AB  
**Example input:** `filepath = '/Users/luna/Documents/RP1/2_do_cal_and_result/5w3f_A-AB.csv'`


**1.2 & 1.3** Define function and translate the three_letter-code in to one-letter-code. Write the one-letter-code back back to the pandas.DataFrame. 
```
Example output:

(2, 'R') 0.0
(3, 'E') 0.0
...
(10, 'G') 0.0
(11, 'Q') 33.2
```
Finally, generate the PDB sequence with contain single-letter-code, report the sequence length to screen.

**1.4** Determine the minimum and the maximum index of residues in the PDB sequence. Report the start and the end of continue sequence blocks to screen. Report any missing blocks in the middle.
- This stop provides information for getting the correct alignment in the next step. The PDB sequence might start or might not start from index 1, and finish at varies numbers. If not starting from 1, this means the PDB sequence has data missing at the beginning of the UniProt sequence.
   
- If only one block is detected, this means the sequenced PDB sequence is complete, there is no data missing in the middle of the block. If there are more than block detected, this means "deletion" mutation exist in the middle. Manually adjustment will be required in later steps.
  
```
Example output 1: --- "perfect alignment"

For the corresponding sequence in PDB model 5w3f, the PDB aa range: 
min: 1, max: 440

Identified PDB aa block:
1(M)-440(S)

Missing PDB aa:
None
```
```
Example output 2: --- have data missing ("deletion") at the beginning of the sequence

For the corresponding sequence in PDB model 1id3, the PDB aa range: 
min: 38, max: 134

Identified PDB aa block:
38(P)-134(R)

Missing PDB aa:
None
```
```
Example output 3: --- have data ("deletion") missing in the middle of the sequence

For the corresponding sequence in PDB model 2uv8, the PDB aa range: 
min: 1, max: 1747

Identified PDB aa block:
1(M)-94(P)
140(I)-179(K)
181(T)-302(L)
328(L)-540(Q)
599(M)-875(T)
881(N)-1747(A)

Missing PDB aa:
95-139
180
303-327
541-598
876-880
```

**1.5** 
Extract the UniPort sequence from file. For convinence, this step can be performed by setting up a local **uniprot_seq.txt**, then manually copy and paste only the UniPort sequence data in FASTA form (including the title line start with ">") for different subunits.  
**Example input:** `uniprot_filepath = '/Users/luna/Documents/RP1/2_do_cal_and_result/uniprot_seq.txt'`

```
Example output:

The Uniprot sequence of P09733 is loaded, length: 447
MREVISINVGQAGCQIGNACWELYSLEHGIKPD ... EVGADSYAEEEEF
```

### Part 2 Perform Alignment
**2.1** Align the respect PDB sequence (query) to the UniPort sequence (target),
```
Example output: 
    
target            0 MREVISINVGQAGCQIGNACWELYSLEHGIKPDGHLEDGLSKPKGGEEGFSTFFHETGYG
                  0 -|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
query             0 -REVISINVGQAGCQIGNACWELYSLEHGIKPDGHLEDGLSKPKGGEEGFSTFFHETGYG
                     ...
target          420 EAREDLAALERDYIEVGADSYAEEEEF 447
                420 ||||||||||||||||||||------- 447
query           419 EAREDLAALERDYIEVGADS------- 439
```

**2.2** Extract the PDB and the UniProt sequence in the alignment relationship.
```
Example output: 

aligned_uniprot
MREVISINVGQAGCQIGNACWELYSLEHGIKPD ... EVGADSYAEEEEF
aligned_pdb
MREVISINVGQAGCQIGNACWELYSLEHGIKPD ... EVGADS-------
```

### Part 3 Generate dataframes and dictionaries
**3.1** 
Generating a Dataframe contain information of "Index", "UniProt_Index", "UniProt_AA" from the after-alignment PDB sequence. Any substitution found during alignment will result in an "-" in the "UniProt_AA" column.

**3.2** 
Depends on weather:
1. Substitution or Addition
2. Deletion  

are happened, two set of codes are written to deal with different situations.

A **dictionary_1** contain `key:value = (pdb_index, pdb_aa):rel_value` is generated using the DataFrame generated from **1.3** to add the information into the Dataframe created in **3.1**.
```
Example output: 

(1, 'M') (1, 'M')
(2, 'R') (2, 'R')
(3, 'E') (3, 'E')
...
(446, 'E') (446, '-')
(447, 'F') (447, '-')
```

**3.3** Create **dictionary_2** from the PDB sequence to UniPort alignment relationship, has `key:value = (real_index, uniport_aa):(aa_index, pdb_aa)`

Then, use the `(real_index, uniport_aa)` from the aligned_target (the key of dictionary_2), 
which is the `uniport_key`, to extract the value from dictionary_2, which is the `pdb_key`,
then use the pdb_key to extract the value from dictionary_1, to get the corresponding ASA value.

**3.4** Use the called information to update the DataFrame, save the PDB and UniPort data mapped information into a .csv file.

``` 
Example output:

Exported result in file 5w3f_A_P09733_cal.csv 
     Index  UniProt_Index UniProt_AA PDB_Index PDB_AA  ABS
0        1              1          M         1      M  0.0
1        2              2          R         2      R  0.0
2        3              3          E         3      E  0.0
3        4              4          V         4      V  0.0
4        5              5          I         5      I  0.0
..     ...            ...        ...       ...    ...  ...
442    443            443          E                -     
443    444            444          E                -     
444    445            445          E                -     
445    446            446          E                -     
446    447            447          F                -     

[447 rows x 6 columns]
```

### Part 4 Calculate the moment(M)
**4.1** Calculate the Absolute Moment (M-abs) --- by equation: `M = sum of [r * (i - m)]`  
(this step doesn't have the meaning by itself, just to check the calculation process)  

**4.2** Calculate the Relative Moment (M-rel) --- by equation: `show in the principle figure above`

where:
- `n` --- the total length of UniProt sequence (n = max(UniProt_Index))
- `m` --- the middle value that can separate the UniProt sequence into equivalent upper and lower two sections. (This is to make sure the REl value for aa counting form both ends has the same weight, so they can counter each other)
- `i` --- the UniProt_Index of each PDB aa
- `r` --- the ASA value of each PDB aa, when the data in the ABS column is not 0.0 and there is a corresponding UniProt aa for the PDB aa. (This is to make sure the calculation is based on the UniProt sequence, so any addition from the PDB sequence would not affect the calculation)

---

### Note:

This work only able to give a .ipynb notebook to run manually instead of a commend line script due to the complexity for this calculation.  

**--- The bottle neck steps are:**

(1) Compare to the **UniPort sequence**, small or large sections of sequencing data can be missing in the **PDB sequence** at the beginning or in the middle of the UniPort sequence (due to the limitation of PDB structure detection). 
  
  This cause the index `best_alignment` (`= alignments[0]`, by default) has to be manually selected to get the correct alignment (based on information from code Part 1). If many sections of the sequence data is missing in the PDB sequence, the number of possible alignments can be as large as in the range of 10000 to 100000; The index will be impossible to identify manually. To reduce the possibility, the UniPort sequence in  the .txt file this is missing at the beginning can be manually removed from the sample.txt file before alignment and added back when exporting tables in step 3.4 (Notice, if do so, the UniPort index in 3.1 also need to be changed, see the flowchart above and the ***Example 4*** below). 

(2) From practical experience, the PDB sequence and the UniProt sequence are the same in most of the time, however, three "mutations" can happen in the alignment of the **PDB sequence** to the **UniPort sequence**:  
  - Substitution  
  - Addition 
  - Deletion  

If any of the three "mutation" happen during alignment, the method (in step 3.2) for calculation has to be manually decided to ensure correct output. If performing "for addition and substitution", the index in step 3.3 also need to be changed correspondingly (see the flowchart above and the ***Example 2*** below).
However, from testing, this code is not yet perfect and doesn't 100% solve all situation, as the substituted codes can not be output correctly in table if there is a more than one mutation at the same time (e.g. combined substitution and deletion) and the index of these substituted codes need a manual check. But this code at least give an solution to enable calculation for most of the cases. Suggestions for improvement are welcome!

### Examples:
The cam.ipynb file in repository is given as a template to show the framework. In addition, four pairs of files are also given to show example usage that : 
- Perfect alignment --- best alignment = alignments[0]
- Non perfect alignment --- best alignment ≠ alignments[0]

> **Example 1:** "no mutation" and "perfect alignment"  
<crm_5w3f_A_P09733> and <crm_5w3f_B_P02557>

> **Example 2:** "has mutation" (substitution or addition) and "non perfect alignment, but no manual sequence removal + add back" 
<crm_1id3_A_P61830.ipynb> 

> **Example 3:** "has mutation" (deletion) and "non perfect alignment, but no manual sequence removal + add back" 
<crm_8dar_A-AB_P25694.ipynb> and <crm_8dar_B-AB_P25694.ipynb>

> **Example 4:** "has mutation" (deletion)" and "non perfect alignment, that has manual sequence removal + add back" 
<crm_3o8o_A_P16861.ipynb> and <crm_3o8o_B_P16862.ipynb>