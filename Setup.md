1. Install python3 on your machine

    1.  We are using Python version 3.7.3
    2. https://www.python.org/downloads/release/python-373/

2. Install python3-venv on your machine

    1. https://docs.python.org/3/library/venv.html

3. Create a virtual environment using python3-venv

    1. The command should look something like `python -m venv venv`
    2. `venv` is the virtual environment package

4. Activate the virtual environment

    1. Start a git bash session by using the command `bash`
    2. Run the command `source` with script `activate` which lives in the virtual environment
        1. On Windows it will be at source <PATH_TO_VENV>/venv/Scripts/activate
        2.On Linux(MAC?) it will be at source <PATH_TO_VENV>/venv/bin/activate
    3. Now `(venv)` should appear above the prompt

5. 