# GetFX TO DO

## Phase 1
- [x] `print(GetFX('USD'))` will nicely print the result - override `__str__()` method in GetFX base class
- [x] try to apply different monkey patching: [see pytest docs ](https://docs.pytest.org/en/stable/monkeypatch.html#monkeypatching-returned-objects-building-mock-classes) and apply yield teardown method - **not done**: check in book to order if/how to apply monkey patching in fixtures that return value using `yield` statement
- [x] consider if pytest.params could be used (**not done**)
- [x] split to target classes/packages 
- [x] consider to write test for base class:
  - GetFX object created
  - constructor attributes are present 
  - _delete() method is present (iscallable) (**not done**)
  - _get_request() and _store_response() are raising NotImplementedError
  - __str__() returns a string (without checking specifics)
- [x] consider moving parser to separate class (?) and write unit tests for it (with mocked NBP connection)
- [x] consider how really packages and modules should be created. Do we need 3 packages? How they should be created?
- [x] document methods, classes, packages; publish documentation; 
  - https://www.python.org/dev/peps/pep-0257/
  - https://www.python.org/dev/peps/pep-0008/#documentation-strings
- [x] apply github CI
- [x] [coverage.py](https://coverage.readthedocs.io/en/coverage-5.2.1/source.html) 
  - use `omit` to ignore tests folder. Then check results on [coveralls](https://coveralls.io/github/kniklas/get-fx)
  - or add new test for __main__() when is invoked from command line
- [x] rebase / squash master and other branches
- [ ] package 
  - familiarize with these links: [tutorial](https://packaging.python.org/tutorials/packaging-projects/), [Packaging and distributing](https://packaging.python.org/guides/distributing-packages-using-setuptools/), [Setup tools doc](https://setuptools.readthedocs.io/en/latest/setuptools.html), [sample project](https://github.com/pypa/sampleproject)
  - and more materials: [structure pitfalls](https://blog.ionelmc.ro/2014/05/25/python-packaging/#the-structure), [more pitfalls](https://blog.ionelmc.ro/2014/06/25/python-packaging-pitfalls/), [pytest good integration patterns](https://docs.pytest.org/en/stable/goodpractices.html), and general article on [modules and packages](https://realpython.com/python-modules-packages/)
  - [ ] check badger from [here](https://pypi.org/project/nameless/) and [requires.io](https://requires.io/github/ionelmc/cookiecutter-pylibrary/requirements/?branch=master)
  - [ ] verify if `setup.cfg` is required for [coverage.py](https://coverage.readthedocs.io/en/coverage-5.2.1/source.html) or maybe `setup.py` is enough - [check this](https://github.com/marketplace/actions/coveralls-python)
  - [ ] add to development hints about using tax and tox-pyenv: https://pypi.org/project/tox-pyenv/
  - [x] determine License and update Readme
  - [x] set-up versions correctly accordingly to [PEP-440](https://www.python.org/dev/peps/pep-0440/)
  - [x] create CONTRIBUTE.md or DEVELOP.md
  - [x] consider if/how to publish package on github repo page
  - [x] consider what / if development tools could be installed with the package
  - [x] *optional* consider make install to copy package to /usr/local/share and link to /usr/local/bin; however this installation requires virtual environment with dependent packages! So not sure if it makes sense, or maybe better create pip package first?
- [x] documentation RST ; 
  - sphinx; 
  - where to host? ([readthedocs](https://readthedocs.org/) or [github pages](https://pages.github.com/))
- [x] experiment with pull requests and safeguards (linting, testing)
- [-] consider keeping docstring version of code in separate branch (branched from master)
- [x] [coveralls](https://github.com/marketplace/actions/coveralls-python) try to keep only one job if possible (?) or we have to use two? 
- [ ] push all to master + make public

To do:
- add in readme information where changes are published:
	- documentation: staging and prod
	- package
<MERGE to DEV>

- remove old folder (getfx-staging) on : https://github.com/kniklas/pages-staging

- <FEAT> parametrise publish depending on target branch:
	- dev & PR
	- master & PR

- <FEAT> parametrise package publish depending on target branch:
	- dev
	- master

- <FEAT> revise structure of GitHub Actions into jobs / steps, etc.

## Phase 2
- [ ] consider creation of homebrew package
- [ ] consider creation of apt package
- [ ] import FX-es from page (directly, or from directory?) to SQL lite DB
- [ ] store FX-es in SQL lite DB and write tests for that

## Phase 3
- [ ] write another module that analyses historic FX rates to get optimal investment (buying) strategy. It will use FX-es stored in GetFX database, eventually will fetch new ones (?)