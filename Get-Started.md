This instruction helps you to set up a local-dev environment for testScheduler. 

# Minimum requirements
- MacOS: 10.13 or higher
- Python: 3.5 or higher
- git: 2.31.0 or higher

# Setup
1. Go to a directory for the project
   > `$ cd /somePath`
1. Clone the testScheduler repository from GitHub
   > `$ git clone git@github.com:QueriumCorp/testScheduler.git`
1. Create a virtual environment for the project. More information on why we need it: [Virtual Environments and Packages](https://docs.python.org/3/tutorial/venv.html)
   > `$ python3 -m venv /testScheduler/.venv`
1. Change to the testScheduler directory
   > `cd testScheduler`
1. Activate the virtual environment
   > `$ source .venv/bin/activate`
1. Install the required modules for the project
   > `$ pip install -r requirements.txt`
1. ..... CODING .....
1. *If you install any additional modules for the project, update the requirements.txt. Important: read the footnote!
   > `$ pip freeze > requiremetns.txt`
1. Deactivate the virtual environment
   > `$ deactivate`

*The testScheduler service is hosted on ai00 (swProd00). ai00 is running python 3.5.2. If you install any additional modules make sure that they are compatible with python 3.5.2. It is recommended to install the new modules on ai00 first. Then install the same version locally. Use the following command to see modules and their version

`$ pip list`