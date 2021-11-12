There is a very simple release process for the CLI.

1. Run `git tag [version]`
2. Run `python setup.py sdist bdist_wheel`
3. Run `twine upload dist/tiledb-cli-*`; make sure version is correct - it should not say `dev` in the wheel name