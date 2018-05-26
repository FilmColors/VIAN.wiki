# Welcome to the VIAN wiki!

## Content
* Installation
* Analyses

## Installation

### The Fast Way
1. Download and Install the latest **VLC** [from here](https://www.videolan.org/vlc/)
2. Download and Install the latest **Anaconda for Python 3** [from here](https://www.anaconda.com/download/)
4. In a Terminal 

    `cd /somewhere/VIAN/`

5. Create the Environment:

   Windows: `conda env create -f install/env/env_win64.yml`
   
   OSX: `conda env create -f install/env/env_osx.yml`

6. Run VIAN:

   `cd /somewhere/VIAN/`

   `python main.py`


### A Logophile's Way

1. Download and Install the latest **VLC** [from here](https://www.videolan.org/vlc/)
2. Download and Install the latest **Anaconda for Python 3** [from here](https://www.anaconda.com/download/)
3. In Anaconda, create a new Environment using: 

    `conda create --name vian_env`

4. Activate the Environment:

   Windows: `activate vian_env`

   OSX and Linux: `source activate vian_env`

5. Install the Dependencies:

   `conda install -c anaconda pyqt`

   `conda install -c conda-forge opencv`

   `conda install -c anaconda requests`

   `conda install -c conda-forge pyqtgraph`

   `conda install -c anaconda networkx`

   `conda install -c anaconda scikit-learn`

   `conda install -c conda-forge pyftpdlib `

   `pip install dataset`
   
   `pip install fastcluster`

6. Run VIAN:

   `cd Path/To/Your/VIAN/main.py`

   `python main.py`


## Analyses
Each analysis has it's own page on the wiki to monitor the current theory behind and a connected Issue for open discussion. Refere to the side-panel for the individual wiki pages.