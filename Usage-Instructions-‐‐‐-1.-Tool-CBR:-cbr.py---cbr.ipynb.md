### Arguments:
**Positional arguments:**  
- `path`                  path to a PDB file or a folder containing PDB files

**Options:**  
- `-h, --help`            show this help message and exit  
- `-a, --all`             process all chains in each model  
- `-p PART [PART ...], --part PART [PART ...]` process a part of chains in each model, require at least two chain IDs, e.g. -p A B C  
- `-d, --designated`      process two designated chains in each model
- `-e, --example`         show example usage

---

### This tool has 3 modes:
1. **Mode [-a --all]:** Process all chains in each model
   
   Input example: `python ./cbr.py 2uv8.pdb -a`

2. **Mode [-p --part]:** Process a part of chains in each model  
   This mode run similar to the -a --all mode, but only process data for partial chains.  
   It requires to specify the chains IDs after -p flag (case sensitive).
   
   e.g. PDB model 6oa9 has 10 chains ['A','B','C','D','E','F','G','H','I','J']  
   Input example: `python ./cbr.py 2uv8.pdb -p A B E F`  
   
   This mode will only perform calculation on the unique two-chian-complex combinations between these four chains.

3. **Mode [-d --designated]:** Process two designated chains in each model  
   This mode only run on designated two chains of each PDB model.

   e.g. PDB model 6oa9 has 10 chains ['A','B','C','D','E','F','G','H','I','J']  
   Input example: `python ./cbr.py 2uv8.pdb -d`
    
    The IDs of chains in this .pdb file will be print to screen, then an input request will popup.  
    Enter e.g. A B (case sensitive) in input popup, the program will only perform calculation on the unique combination of these 2 chains.

### This tool perform calculations in two stages:
1. **Stage 1:**  
    Generates .pdb files for each individual chain and all possible unique two-chain-complex combinations.  
    e.g. for PDB model 4ffb has 3 chains ['A','B','C'], generate:  
    >"4ffb_A.pdb", "4ffb_B.pdb", "4ffb_C.pdb",  
    >"4ffb_AB.pdb", "4ffb_AC.pdb", "4ffb_BC.pdb"
        
2. **Stage 2:** --- will only perform if select "y" in the popup: "Type "y" to run or "n" to quit:"

   (1) Calculate the absolute and relative accessibility of residues by the .pdb files, get:  
   >"4ffb_A.rsa", "4ffb_B.rsa", "4ffb_C.rsa",  
   >"4ffb_AB.rsa", "4ffb_AC.rsa", "4ffb_BC.rsa"
       
   (2) Calculate the subtracted data of each unique two-chain-complex by the data of 
       its consisted two individual chains, get e.g.:  
   >"4ffb_A-AB.csv", "4ffb_B-AB.csv",  
   >"4ffb_A-AC.csv", "4ffb_C-AC.csv",  
   >"4ffb_B-BC.csv", "4ffb_C-BC.csv"
            
   (3) If there is any, write the data of buried residues, get e.g.:  
   >"4ffb_A-AB_buried_residues.csv", "4ffb_B-AB_buried_residues.csv",  
   >"4ffb_A-AC_buried_residues.csv", "4ffb_C-AC_buried_residues.csv",  
   >"4ffb_B-BC_buried_residues.csv", "4ffb_C-BC_buried_residues.csv"

---

### Note: 
1. The PDB model name can not contain ".", "-", or "_", otherwise would cause error.
   The conventional 4 letter + number name is recommended, e.g. 5w3f
2. You have to make sure the "naccess" program export .rsa files to the right directory that this 
   script can read in, otherwise would cause error. By default, this script read in .rsa files from 
   the same directory it is located in. You can change the output pathway in the "naccess" scrip.

### Examples:  
The .pdb file and the resulted output files calculated by tool CBR for protein complex insulin (PDB: 2ptc) is given as an example.