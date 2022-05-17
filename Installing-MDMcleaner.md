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

# Installing MDMcleaner Option 3: downloading or cloning this repository (the most complicated option) [![GitHub version](https://badge.fury.io/gh/KIT-IBG-5%2Fmdmcleaner.svg)](https://badge.fury.io/gh/KIT-IBG-5%2Fmdmcleaner)

   **A.) first download and install the [above listed dependencies](#Dependencies)**

   **B.) download the mdmcleaner source code***

The basic mdmcleaner pipeline can simply be downloaded from the github_repository.

This can be done, e.g. by downloading the most recent version as [zip-archive](https://github.com/KIT-IBG-5/mdmcleaner/archive/refs/heads/master.zip) and then uncompressing it:
```
wget https://github.com/KIT-IBG-5/mdmcleaner/archive/refs/heads/master.zip && unzip master.zip && rm master.zip && mv mdmcleaner-master mdmcleaner
```
_Alternatively_ you could simply clone this repository using git:
```
git clone https://github.com/KIT-IBG-5/mdmcleaner.git
```

**C.) specify the mdmcleaner location**

in order to run mdmcleaner you would either always have to specify the full path to ```mdmcleaner.py```, OR you could [add the mdmcleaner-folder to your PATH variable](https://gist.github.com/nex3/c395b2f8fd4b02068be37c961301caa7#linux) by modifying the .bash_rc file located in your home folder:

**C1.)** first always remember to backup your bashrc file:
```
cp .bash_rc .bashrc.bkp
```
**C2.)** then open your bash_rc file with your text-editor of choice (e.g. nano)
```
nano .bashrc
```
add the following line (**If you are using conda and have conda initialized in your ```bashrc```, add that line _after_ the conda initialization part**), then save and close your bash_rc. finally close and reopen your terminal.
```
export PATH="$PATH:/absolute/path/to/mdmcleaner"
```
_alternatively,_ if you are _not_ (yet) using conda, you can also automatically append that line to your ```.bash_rc``` by using:
```
echo 'export PATH="$PATH:/absolute/path/to/mdmcleaner"' >> .bashrc
```
**ATTENTION: it is fundamental to use _DOUBLE_ redirection symbols (```>>```) and _NOT_ single ones !!! ALso it is fundamental to use the combination of single (') and double (") quotes _exactly_ as given above!** 

In order to run MDMcleaner you now have to run ```mdmcleaner.py``` (if you did not install via pip or conda, you need to add the extension). 

