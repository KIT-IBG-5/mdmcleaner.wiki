# Dependencies:
- python 3.7+
- biopython v.1.78+
- wget v.1.19+ (downloading reference datasets)
- ncbi-blast v.2.10.1+ (aligning nucleotide sequences)
- diamond v.2.0.6+ (aligning amino acid sequences)
- hmmer v.3.3.1+ (detecting conserved marker genes)
- barrnap v.0.9+ (detecting ribosomal RNA genes)
- aragorn v 1.2.38+ (detecting tRNA genes)
- prodigal v 2.6.3 (ORF/CDS-prediction)
MDMcleaner only runs on UNIX plattforms

# Installing MDMcleaner (and all dependencies) Option 1: ![](https://anaconda.org/bioconda/mdmcleaner/badges/installer/conda.svg)
  **Creating a dedicated environment:**
  - run ```conda create -n mdmcleaner_env -c bioconda mdmcleaner```
  - then run ```conda activate mdmcleaner_env``´ to activate and ```conda deactivate``` to deactivate
  **Installing into currently active conda environment:**
  - run ```conda install -c bioconda mdmcleaner```

# Installing MDMcleaner Option 2: installing via pip [![PyPI version](https://badge.fury.io/py/mdmcleaner.svg)](https://badge.fury.io/py/mdmcleaner)
**A.)** install the [dependencies](#Dependencies).  

**B.)** run ``` pip install mdmcleaner```

# Installing MDMcleaner Option 3: downloading or cloning this repository (to get the most recent development version) [![GitHub version](https://badge.fury.io/gh/KIT-IBG-5%2Fmdmcleaner.svg)](https://badge.fury.io/gh/KIT-IBG-5%2Fmdmcleaner)

   **A.) first download and install the [above listed dependencies](#Dependencies)**

   **B.) download the mdmcleaner source code**

The basic mdmcleaner pipeline can simply be downloaded from the github_repository.

This can be done, e.g. by downloading the most recent version as [zip-archive](https://github.com/KIT-IBG-5/mdmcleaner/archive/refs/heads/master.zip) and then uncompressing it:
```
wget https://github.com/KIT-IBG-5/mdmcleaner/archive/refs/heads/master.zip && unzip master.zip && rm master.zip && mv mdmcleaner-master mdmcleaner
```
_Alternatively_ you could simply clone this repository using git:
```
git clone https://github.com/KIT-IBG-5/mdmcleaner.git
```

   **C.) create local wheel and install from that**
 - enter the repository folder: ```cd mdmcleaner```
 - create wheel: ```python setup.py bdist_wheel```
 - install from local wheel file: ```pip install dist/*.whl```