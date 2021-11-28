1. Find (`grep -nr DEBUGGING`) and remove DEBUGGING statements
1. Verify `CHANGELOG.md` is up to date
1. `find . -type f -name "*.py" | xargs pylint --score=no`
1. `pycodestyle --max-line-length=100 ./`
1. Verify `README.md` is accurate