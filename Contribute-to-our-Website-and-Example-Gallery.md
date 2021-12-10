Find informations and hints that might help you in case you are interested in contributing to our [website](https://docs.doubleml.org/stable/index.html) and [Example Gallery](https://docs.doubleml.org/stable/examples/index.html). 

## Get in touch with us 💬 

To get in touch with us, please open a new issue in our GitHub repository of the online documentation https://github.com/DoubleML/doubleml-docs. Please tell us in the issue what you plan to contribute: What do you want to change in the documentation (e.g., fix a typo in the [User Guide](https://docs.doubleml.org/stable/guide/guide.html) or add a new chapter?) or what kind of example do you want to add to the [Example Gallery](https://docs.doubleml.org/stable/examples/index.html). 

## Step-by-Step Guide: Add an Example to the [DoubleML Example Gallery](https://docs.doubleml.org/stable/examples/index.html)

We are continuously extending our [Example Gallery](https://docs.doubleml.org/stable/examples/index.html) and encourage contributors to add reproducible notebooks in either R or Python or both languages.

Main steps for adding an example to the gallery

* Clone or fork the GitHub repository https://github.com/DoubleML/doubleml-docs and open your own branch. The name of the branch should start with a short acronym and be meaningful.
  + Example: "Sarah" who wants to add an example on how to use DoubleML for estimation a causal effect in a randomized controlled trail and hence open a branch "S-RCT".
* The notebook example itself is a Jupyter Notebook (with a Python or R Kernel) that you add to the directory `doubleml-docs/doc/examples/`.
* The title of the notebook should start with the language you use.
  + "R: Evaluation of a randomized controlled trial"
* Helpful resources: A helpful resource to structure your case study might be the [DoubleML](https://docs.doubleml.org/stable/workflow/workflow.html), the already existing examples in the [gallery](https://docs.doubleml.org/stable/examples/index.html) and [the user guide](https://docs.doubleml.org/stable/guide/guide.html).
* Add the notebook to `doubleml-docs/doc/examples/index.rst` in order to have it listed in the Sandbox section of our gallery.
* Once you are done with all chaneges, open a pull request and tag us for review. Once we have reviewed the example, we will add it to the main sections (R, Python or both). 

In case you have any questions while working on the examples, just contact us, e.g., by tagging [@MalteKurz](https://github.com/MalteKurz) or [@PhilippBach](https://github.com/PhilippBach/) in the GitHub issue.

## Code of Conduct

Contributors to DoubleML are required to comply to our [Code of Conduct](https://github.com/DoubleML/doubleml-docs/wiki/DoubleML-Code-of-Conduct).
