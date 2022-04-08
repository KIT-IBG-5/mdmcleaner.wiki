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

# installing the dependencies using conda
The by far easiest way to install all dependencies is simply to use [(bio-)conda](http://www.ddocent.com//bioconda/).

**A.)** if you are not yet using conda, install and initialize it (it does not require any admin rights to use or install!)

**B.)** create a designated mdmcleaner environment that contains all above listed dependencies:
```
conda create -y -n mdmcleaner_env python=3.10 biopython blast=2.12.0 diamond hmmer barrnap aragorn prodigal
```

**C.)** whenever you want to use mdmcleaner, simply activate the corresponding environment first
```
conda activate mdmcleaner
```
to deactivate the conda environment again, simply run:
```
conda deactivate
```

# Installing MDMcleaner Option 1: installing via pip
**A.)** activate your above mentioned mdmcleaner conda environment
``` conda activate mdmcleaner```

**B.)** then simply use pip to install mdmceaner into this environment
``` pip install mdmcleaner```

**C.)** Thats it! Now you can simply run the ```mdmcleaner``` wrapper script which is already deposited in your PATH

# Installing MDMcleaner Option 2: downloading or cloning this repository (the more complicated option)
## downloading
The basic pipeline (without dependencies) can simply be downloaded from the github_repository.

This can be done, e.g. by downloading the most recent version as [zip-archive](https://github.com/KIT-IBG-5/mdmcleaner/archive/refs/heads/master.zip) and then uncompressing it:
```
wget https://github.com/KIT-IBG-5/mdmcleaner/archive/refs/heads/master.zip && unzip master.zip && rm master.zip && mv mdmcleaner-master mdmcleaner
```
_Alternatively_ you could simply clone this repository using git:
```
git clone https://github.com/KIT-IBG-5/mdmcleaner.git
```
## specifying the mdmcleaner location
in order to run mdmcleaner you would either always have to specify the full path to ```mdmcleaner.py```, OR you could [add the mdmcleaner-folder to your PATH variable](https://gist.github.com/nex3/c395b2f8fd4b02068be37c961301caa7#linux) by modifying the .bash_rc file located in your home folder:

**A.)** first always remember to backup your bashrc file:
```
cp .bash_rc .bashrc.bkp
```
**B1.)** then open your bash_rc file with your text-editor of choice (e.g. nano)
```
nano .bashrc
```
add the following line (**If you are using conda and have conda initialized in your ```bashrc```, add that line _after_ the conda initialization part**), then save and close your bash_rc. finally close and reopen your terminal.
```
export PATH="$PATH:/absolute/path/to/mdmcleaner"
```
**B2.)** if you are _not_ (yet) using conda, you can also automatically append that line to your ```.bash_rc``` by using:
```
echo 'export PATH="$PATH:/absolute/path/to/mdmcleaner"' >> .bashrc
```
**ATTENTION: it is fundamental to use _DOUBLE_ redirection symbols (```>>```) and _NOT_ single ones !!! ALso it is fundamental to use the combination of single (') and double (") quotes _exactly_ as given above!** 

In order to run MDMcleaner you now have to run ```mdmcleaner.py``` (if you did not install via pip, you need to add the extension). However the pipeline still won't be functional until all [dependencies](https://github.com/KIT-IBG-5/mdmcleaner/wiki/Installing-MDMcleaner#installing-the-dependencies-using-conda) have been installed as well...

