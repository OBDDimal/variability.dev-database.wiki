For now, there are 4 types of branches:
* [`main`](https://github.com/OBDDimal/variability.dev/): the current stable version
* [`dev`](https://github.com/OBDDimal/variability.dev/tree/dev): the current development version
* `ms-*`: Development branch for new developments (e.g., `ms-analysis`)
* `issue-*`: Branches for implementing enhancement features / fixing bugs (e.g., `issue-1337`)


### Workflow

* On issue completion: Merge into respective milestone branch, remove issue branch
* On milestone completion: Merge into `dev`, remove milestone branch
* On release: Merge `dev` into `main`, tag version, create release