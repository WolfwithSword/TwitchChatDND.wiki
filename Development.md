To run locally, I highly recommend vscode or pycharm as your IDE to setup the venv easily. To download dependencies, you can run `pip install -r requirements.txt` from within the venv.

This program currently is only building for windows due to the usage of a toast notification package only compatible with windows.

To run the application, simply run `main.py` if in development.

To build with `pyinstaller` a testable executable, either run in a github action (after copying from the actions in the main repository) or reverse-engineer the pyinstaller build command from that actions.yaml. 
