# Guide to using git

The best way to edit and collaborate on notebooks in this repository is to use git. This guide provides a quick tutorial for setting up a project with git, creating your own branch for editing/creating notebooks, and creating pull requests on github so your edits can become part of the repository.

## Required Software
* Git (available to install from ANU’s software centre)
* Anaconda (available to install from ANU’s software centre)

## Initial set-up

1. Start by creating a folder on your computer where all work associated with ENGN3903 will be located
2. Open “Anaconda Prompt”
3. Navigate to the folder you created in step one

    `cd path/to/working/folder`

4. Now we need to set-up a conda virtual environment and install the necessary packages (the virtual environment will be called ‘gee’)

    `conda create -n gee python`

    `conda activate gee`

    `conda install -c conda-forge geemap`

5. Once the above commands are complete (it will take a few minutes) we can launch a jupyterlab instance

    `jupyter lab`

> Henceforth, whenever you wish to work on the ENGN3903 notebooks you need to open Anaconda prompt, change to your working directory, and run `conda activate gee`, followed by `jupyter lab` to launch juypterlab in the virtual environment.

## Start working with git:

To get your own copy of the repository:

1. Open a terminal from the JupyterLab Launcher (click the "+" New Launcher button on the top-left of JupyterLab, then click "Other > Terminal")

2. Clone the notebooks repository by typing:

    `git clone https://github.com/nicolasyounes/engn3903.git`


3. You will now see a new folder called `engn3903`. Enter the notebooks directory by typing:

    `cd engn3903`

## Getting latest updates

If you just cloned the repository, you should have an up-to-date set of notebooks. 
However, it is worth using `git pull` regularly to keep your repository up to date.

## Starting a new branch
1. Start a new branch (using `main` as the base) by typing the command below (replace `branch_to_work_on` with a name of your choice)

    `git checkout -b branch_to_work_on`

## Committing changes and pushing to GitHub
1. See which files you've changed by typing:

    `git status`

2. Add the files you want to commit by typing `git add` followed by the filenames you want to add (or `git add -u` to add everything that git is already tracking (in the case of editing notebooks that already exist in the repo))

    `git add week2/new_notebook.ipynb`

3. Commit the files with a message by typing:

    `git commit -m "Simple, informative commit message"`

5. Push your changes by typing `git push`
    * If this is the first push from this branch, you'll need to type:

    `git push --set-upstream origin branch_to_work_on`

6. Enter your Github username and password to complete the push.

### Creating a pull request on Github

1. When you’ve pushed your changes and are ready for feedback, visit the pull requests page on the ENGN3903 repository: 

    https://github.com/nicolasyounes/engn3903/pulls

2. The name of the temporary branch you just pushed should appear in yellow. Click the green "Compare and make pull request" button to the right.
3. This will take you to the 'Open pull request' page.
4. Add a description of your changes, and select people you’d like to review it

## Contributing to someone else's pull request

1. To make changes/updates/edits to someone else's pull request, first check out the branch you want to edit (e.g. `pull_request_branch`):

    `git checkout --track origin/pull_request_branch`

2. Commit and push any changes you make, which will become part of the open pull request