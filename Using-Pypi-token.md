Using this token
To use this API token:
* Set your username to `__token__`
* Set your password to the token value, including the `pypi-` prefix

For example, if you are using Twine to upload your projects to PyPI, set up your `$HOME/.pypirc` file like this:

```
[testpypi]
  username = __token__
  password = ...
```

For further instructions on how to use this token, visit the [PyPI help page](https://test.pypi.org/help#apitoken).