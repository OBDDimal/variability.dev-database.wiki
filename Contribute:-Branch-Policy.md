For now, there are 4 types of branches:
* [`main`](https://github.com/OBDDimal/variability.dev/): the current stable version
* [`dev`](https://github.com/OBDDimal/variability.dev/tree/dev): the current development version
* `ms-*`: Development branch for new developments
* `issue-*`: Branches for implementing enhancement features / fixing bugs


### Workflow

* On issue completion: Merge into respective milestone branch
* On milestone completion: Merge into `dev`
* On release: Merge `dev` into `main`, tag version, create release