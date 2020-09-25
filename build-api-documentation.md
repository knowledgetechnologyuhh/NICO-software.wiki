# Build API documentation

The api documentation is generated with [Sphinx](http://www.sphinx-doc.org/). It automatically generates class documentations from the source code. This requires all packages to be installed (see [Installation](installation)). Make sure to source the api and pyrep variables so sphinx is able to import everything:

```bash
   source api/activate.bash
   source api/pyrep_env.bash
```

## Standard HTML documentation

To build the API documentation change to the "api-doc" folder and run (depending on what documentation you want to build):

``` bash
make html
```

The resulting documentation can be found at the api-doc/_build folder.
