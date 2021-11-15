There is a very simple release process for the CLI.

1. Run `git tag [version]`
2. Run `python setup.py sdist bdist_wheel`
3. Run `cd dist` and make sure version is correct - it should not say `dev` in the wheel name
4. Run `twine upload tiledb_cli-*`
5. Run `git push origin [version]`