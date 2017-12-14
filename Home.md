Welcome to the django-rest-framework-aggregates wiki!

## How to push a new update to pypi

### Prerequisite

1. Create an account on pypi and pytest:

    - https://testpypi.python.org/pypi
    - https://pypi.python.org/pypi

2. Create a `.pypirc` file

    ```bash
    [distutils]
    index-servers =
      pypi
      pypitest

    [pypi]
    repository=https://upload.pypi.org/legacy/
    username=<pypiname>
    password=<pypipassword>

    [pypitest]
    repository=https://test.pypi.org/legacy/
    username=<pypiname>
    password=<pypipassword>
    ```

3. Be an owner of the pypi package.

### Steps

- In `drf_aggregates/__init__.py` bump the version.

- For major and minor releases create a [github release](https://github.com/ABASystems/django-rest-framework-aggregates/releases) with the proper changelog. 

- Push to Pypi

    Push to test PyPI:
    ```bash
    python setup.py sdist upload -r pypitest
    ```

    Push to live PyPI:
    ```bash
    python setup.py sdist upload -r pypi
    ```