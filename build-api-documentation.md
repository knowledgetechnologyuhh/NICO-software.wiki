# Build API documentation

## Standard HTML documentation

Make sure you have [Sphinx](http://www.sphinx-doc.org/) and [PyPot](https://poppy-project.github.io/pypot/installation.html) installed in your machine. 

To build the API documentation change to the "api-doc" folder and run (depending on what documentation you want to build):

``` bash
make html
```

The resulting documentation can be found at the api-doc/_build folder.

## Wiki documentation

For the wiki use the build option "html", e.g.:

``` bash
make html
```

The resulting documentation can be found _build/html/. 