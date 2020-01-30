To deploy the code to https://test.pypi.org

python setup.py sdist

python3 -m twine upload --repository-url https://test.pypi.org/legacy/ dist/* -c "aitom-0.0.1"

https://test.pypi.org/project/aitom/0.0.1/
