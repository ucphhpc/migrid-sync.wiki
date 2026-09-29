# Coding Style Guide
Collaboration on a coding project like `migrid` becomes easier if _some_ basic coding style rules are agreed on and followed consistently. This helps limiting e.g. code changes in pull requests to the actual functionality without a lot of minor non-functional changes.

We have developed some rules of thumb over the years and are still working on getting them formalized as a complete coding style guide here.
[PEP 8](https://peps.python.org/pep-0008/) is a good base and should generally be followed for everything not explicitly covered here, as should the related [PEP 257](https://peps.python.org/pep-0257/) for doc strings. 
We aim for documenting our code to the extent where it is always easy to figure out what a module, function/method or class does. Importantly that should also be the case for colleagues who didn't write the code or yourself months or years after writing the code. Therefore, please **always** include module level, class and function/method doc strings. 
Extremely simple functions where the name says it all _can_ be excused from this rule, but if in doubt at all please just add one.

We generally aim for line length of at most 80 characters to ease readability in most editors, no matter if they run locally or in a shell on remote systems. The formatting and linting tools we rely on typically have a specific flag or setting to keep with that choice.

We integrate style and format helpers using the `black` and `isort` helpers to follow a style compatible with most of our style rules. Similarly linting is covered there through `pylint` and `ruff`. We may tune or add additional checks in the future.
As an example on can format the `mig/lib/janitor.py` module with:
```
make format-python LINT_ENFORCE_DIRS=mig/lib/janitor.py
```
and check it for obvious errors and other issues with
```
make lint-python LINT_ENFORCE_DIRS=mig/lib/janitor.py
```

In the past we relied on coding style tools like `pylint` and `flake8`. They tend to be somewhat too verbose with the default settings so one might want to filter warnings as we do in our Github [sanity check](https://github.com/ucphhpc/migrid-sync/blob/next/.github/workflows/python-sanity-check.yml) and [stylecheck](https://github.com/ucphhpc/migrid-sync/blob/next/.github/workflows/python-stylecheck.yml) actions. We will eventually move towards using only the make targets in the Github actions, too.