## _Welcome to the DB_similarity_ wiki!_

#### Basics on Jupyter Notebook
* Jupyter Notebooks are completely free and users can download them on their own or as part of Anaconda (recommended) 
* Install Jupyter Notebooks through Anaconda at https://anaconda.org/
* Install RDKit following their installation guide at https://www.rdkit.org/docs/Install.html
  * users will be suggested to create an environment for RDKit
  * users must install all the dependencies inside the newly created RDKit environment
* Then, from the Anaconda Prompt, type: 
  * cd [_environment name_]/bin
  * source activate
  
* Open Jupyter Notebook from the Anaconda suite or using the 'Anaconda Prompt' (installed together with Anaconda)
  * we recommend adding the 'Anaconda prompt' to *favorites* (or Start in Windows) for easy access
  * Users might want to open Jupyter Notebook directly on the directory they want to work on
  * to open Jupyter Notebook on a specific directory, users can type: jupyter notebook [e.g. D:\Github || _desired path_]

`* Once Jyputer Notebook is opened, navigate to the directory where DB_similarity_ was saved to open the notebooks (.ipynb files)`
`* Dependencies required `
	`* Open 'Anaconda Prompt' command line and install the packages:`
		`* NUMPY: type “pip install -U  numpy”`
		`* PANDAS: type “pip install -U  pandas”`
		`* IPYMPL: type “pip install -U  ipympl”`
		`* PLOTLY: type “pip install -U  plotly”`
		`* KALEIDO: type “pip install -U  kaleido”`
		`* MATPLOTLIC: type “pip install -U  matplotlib”`
		`* SCIKIT-LEARN: type “pip install -U  scikit-learn”`
		`* SEABORN: type “pip install -U  seaborn”`

#### Organization of DB_similarity_ Projects:
* Each DB_similarity_project should be contained in its own directory
  * In this directory, users must have the .csv source files to be used as "df_target" inside DB_similarity_
  * The filename for this source .csv file must be the same as the DB_similarity_project 


#### TIPS to know about Python and Jupyter Notebook:
* Jupyter is a web application used to create documents that integrate codes, information text, and results

	* each notebook document (.ipynb) is separated into cells that can be used for codes, texts, and others

	* Markdown: when a cell is set as Markdown, users can add text as a markup language to provide information for other users

	* Code: when a cell is set as Code, users can add code lines for programming

* use %pwd to print the current directory
* use %ls to show all files in the current directory
* use %Who to list all variables
* to run a cell with code lines, use "Ctrl + Enter" (or the button "Run")
* Remember to always shutdown the kernel after using each notebook

	* Kernel --> Shutdown

### Get Organized: Each project can be represented as its own directory inside the main directory of DBsimilarity
* Download the main DBsimilarity directory to a local of choice on your computer
	* using the dropdown button "Code", click on Download ZIP to download the full contend

* Each project should be organized as a new directory inside the main DBsimilarity directory with all necessary inputs
* The .ipynb files (notebooks) should also be located in this main directory
	* users should copy and rename each .ipynb file (notebook) according to their projects 
	* users should delete unused options from each .ipynb file (notebook) according to their projects

### Structure Classifications
* Structure classifications can be achieved through ClassyFire (Djoumbou et al 2016) and NPClassifier (Kim et al 2021).
     * ClassyFire is available on a web server that assigns a hierarchical taxonomy to chemical structures based on their InChIKey strings.
          * Users can open the saved CSV file and copy the InChIKey column to past at https://cfb.fiehnlab.ucdavis.edu/
     * NPClassifier is a machine learning-based method that uses SMILES strings to predict and classify natural products with a taxonomy linked to biosynthetic pathways and structural features.
          * The CSV file is produced by the script in the right format to be submitted in the GNPS platform using the NPClassifier method.

### Aid for dereplication on MS and NMR
* DBsimilarity produces the CSV file in the right format to be used on MZMine for annotation using the access Custom Database using MS (at level 1).
     * MZMine is open-source and vendor-free software designed for MS data processing, which is mainly used for chromatographic peak detection and deconvolution based on the MS data associated with each mass spectrum.

* DBsimilarity also produces the CSV file (candidate list) in the right format to be used on NMRfilter (https://github.com/stefhk3/nmrfilter) for compound annotation using 2D NMR.
     * NMRfilter is open-source and vendor-free software designed to enable compound annotations using 2D NMR data.

### Similarity Network on Cytoscape
* Users are pointed to Cytoscape to plot their similarity networks.
     * Using Cytoscape: File → Import → Network from File
       * Select the CSV file produced at the end of DBsimilarity, opting for the first two columns as 'Source' and 'Target'
     * Once the networks are plotted, users can import other CSV files as node attributes: File → Import → Table from File


## Visit other of our tool
##### DAFdiscovery: https://github.com/RicardoMBorges/DAFdiscovery

##### NMRfilter: https://github.com/stefhk3/nmrfilter
