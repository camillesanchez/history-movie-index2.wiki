* _to create a virtual environment (-p allows to flag a specific version of python):_

        virtualenv -p python3 |name of environment|

* _to activate already created virtual environment:_

        source |name of environment|/bin/activate

* _to install module in virtual environment:_

        pip install |name of module|

* _to check version of module:_

        which |name of module|

* _to list all the packages:_

        pip list

* _to create a file with a list of all the packages in virtual environment:_

        pip freeze > requirements.txt

* _to install the same requirements than in the file:_

        pip install -r requirements.txt

* _if virtual environment activated, to deactivate it:_

        deactivate

* _once deactivated, to delete a virtual environment:_

        rm -rf |name of environment|

[Link to tutorial](https://www.youtube.com/watch?v=N5vscPTWKOk)

[Link to virtualenv guide](https://docs.python-guide.org/dev/virtualenvs/)