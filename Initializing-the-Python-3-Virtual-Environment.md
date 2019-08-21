To run SDSC directly from the Git repository, do:

1. Clone or fork this repository.

1. Make sure the packages `python3` and `python3-devel` are installed on your system. 

1. Create a Python 3 virtual environment:

        $ python3 -m venv

1. Activate the Python 3 virtual environment:

        $ source env/bin/activate

1. Upgrade `pip` and `setuptools`:

        $ pip install -U pip setuptools

1. Install all requirements:

        $ pip install -r test_requirements.txt

   (Watch for error messages -- for example, you may need additional system packages.)

To be able to run SDSC or its testcases, make sure you stick to the terminal with the enabled Python virtual environment.

To leave the virtual environment, run `deactivate`.
