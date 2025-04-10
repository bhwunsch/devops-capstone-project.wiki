## create virtual environment - ven
`python -m venv venv`

windows: `.\venv\Scripts\Activate`

linux: `source venv/bin/activate`

`pip install -r requirements.txt`

### Create 32-bit python virtual environment

Using 32-bit python 3.12 as example

`py -3.12-32 -m venv venv32`


## install 32-bit python

download the python version executable from python repository online - run executable and install version.  Make sure its set to path

To check which versions you have

`py -0`

To use a version you use the prefix command

`py -VERSION {stuff you want to do}`

Example: To use 32-bit python version 3.12 to install pyinstaller

`py -3.12-32 -m pip install pyinstaller`

## logging setup

### In function
`# Set logger`

`logger = logging.getLogger(__name__)`

`if logger.hasHandlers():`

    `logger.handlers.clear()  # Clears any existing handlers`

`logger.setLevel(logging.DEBUG)`

Put logging-dependent packages AFTER you set up main script's logging 

### In main script
`# Set up logging
logging.basicConfig(
        level=logging.DEBUG,
        format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    )`


## how to get requirements.txt
Set up and activate your venv.  Install all dependencies
`pip freeze > requirements.txt`


## create python executable
`pip install pyinstaller`
`pyinstaller --onefile --add-data "assets;assets" main.py`

format for adding assets (files, folders, images, etc.): "source_folder;destination_folder" (note the semicolon ; on Windows).

Note: on Windows use ; between source and destination. On Mac/Linux you would use :  
