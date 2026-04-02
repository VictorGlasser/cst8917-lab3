# CST8917 Lab 3

## YouTube Video: 
https://youtu.be/tsb5ZuPE86w

## Setup Instructions
- Clone Repo into an empty folder
- Press F1 → Azure Functions: Create New Project...
- Choose a new empty folder (ex. FleetBookFunctionApp)
- Select Python as your Language
- Select Python 3.11 or 3.12 as your interpreter
- Skip template selection
- Select Open in current window for Open project
- instal packages with the following:
    `source .venv/bin/activate`
    `python -m pip install -r requirements.txt`
- for local testing, Press F1 → Azurite: Start
- to start toe Function App, use the command `func start` 
- If you have the rest client extension for VSCode installed, you can use test-function.http to send request to validate that the function is functional.