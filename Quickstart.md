## 1. Downloading:

Before downloading visualCaseGen, make sure that you have both `git` and `svn` libraries installed on your machine. 

visualCaseGen is currently distributed with a CESM version based on cesm2_3_beta09. To check out this CESM version and to download all of its components including visualCaseGen, run the following commands.

    git clone https://github.com/alperaltuntas/cesm.git -b cesm2_3_beta09_gui cesm2_3_beta09_gui
    cd cesm2_3_beta09_gui
    ./manage_externals/checkout_externals -o

## 2. Prerequisities:
 *(Skip to Section 3 if you are running on cheyenne.)* 

 - Operating system: Linux | OSX.
 - conda: https://docs.conda.io/en/latest/
 - All libraries required by CESM, including but not limited to `git`, `git-lfs`, `svn`, and `xmllint`.
 - To be able create and run cases with (or without) visualCaseGen, you need to port CESM to your local machine. Follow the instructions on:  https://esmci.github.io/cime/versions/master/html/users_guide/porting-cime.html


## 3. Installation:

 Run the following commands inside your local copy of cesm2_3_beta09_gui for installing the visualCaseGen library:

    cd visualCaseGen
    conda env create -f environment.yml

The above command will install a new conda environment called `visualCaseGen`. Before each session, make sure to activate this environment by running:

    conda activate visualCaseGen

## 4. Launching visualCaseGen

### On Cheyenne:

- On a web browser, go to: `https://jupyterhub.hpc.ucar.edu/`
- Start a server by clicking on `Production`. Then click on `Start` button. You may then select `Cheyenne login node` as your cluster selection and hit `Launch server`.
- After the Jupyter service is launched, locate the File Browser panel on the left. 
- Find your `cesm2_3_beta09_gui` copy and double click on it.
- Then, double click on the `visualCaseGen` directory. Within the `visualCaseGen` directory, find the `GUI.ipynb` notebook file and double click on it to launch the notebook.
- Before running the notebook cell, make sure that your Python kernel is set to `visualCaseGen`. The kernel selection is shown on top right corner next to a circle.
- Finally, click on the `from visualCaseGen import gui; gui` cell and hit `shift`+`return`.   

### On your local machine:

- If you are not there already, navigate to:
```
cesm2_3_beta09_gui/visualCaseGen
```

- Launch Jupyter Lab by running the following commands on a terminal:

```
conda activate visualCaseGen
jupyter notebook
```

- The above commands should launch jupytero on your browser. Find `GUI.ipynb` file and double click. When the `GUI.ipynb` notebook opens up, select the first cell ( `from visualCaseGen import gui; gui`) and hit `shift`+`return`. If all goes well, the GUI should appear.

### On a container:

*container instructions coming soon*

## 5. Working with visualCaseGen

### Step 1: Preliminaries
When the GUI is launched, the users are prompted to make a couple of preliminary choices: The CESM driver (nuopc or mct) and the Configuration mode:

 - `predefined` configuration mode: Select from configurations predefined within CESM
 - `custom` configuration mode: Build your own compset for a breakthrough CESM experiment.

After having made the preliminary choices, click on the `Confirm` button to move on the next step.

### Step 2: Create Case

*instructions coming soon*


