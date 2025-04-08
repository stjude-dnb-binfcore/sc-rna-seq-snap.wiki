1. Replace the `project_parameters.Config.yaml` with your file paths and parameters.

2. Navigate to an analysis module and run the shell script of interest:
```
cd ./sc-rna-seq-snap/analyses/<module_of_interest>
```


You need to do `sync fork` of your project repo at GitHub before running a module, if your branch is behind the main branch of the `stjude-dnb-binfcore/sc-rna-seq-snap:main`. This will update the main branch of your project repo with the new code and modules (if any). This will add code and not break any analyses already run in your project repo. 

Then navigate to your `./sc-rna-seq-snap` project repo and ensure you are at the `main` branch (in case you have featured branches). If not, you will need to `git checkout` to the main branch.
```
git branch
git checkout main
```

Finally, `git pull` to get the most updated changes and code in your project repo. Please be mindful of any changes in files in your project repo that you have done, e.g., `project_parameters.Config.yaml`. You will need to commit or stash (or restore) the changes to the yaml before completing the pull.

```
git status
git add project_parameters.Config.yaml
git commit -m "Update yaml"
```

```
git config pull.rebase false
git pull
```