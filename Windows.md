## Step 1: Install Python 3.0+
Check if you already have python3 installed. Open `command prompt` and input:

`py -3 --version`

Hit `Enter`

If you get a version number as a response, move on to step 2. If you do not receive a response or receive an error, then follow the instruction found here. [How to Install Python on Windows](https://www.howtogeek.com/197947/how-to-install-python-on-windows/) Any version of Python 3.0+ is required. [Download link](https://www.python.org/downloads/)

Once installed, in `command prompt` input:

`py -3 --version`

Hit `Enter`

to make sure Python is installed.

## Step 2: Install Git and download the files
Check if you already have Git installed. Open `command prompt` and input:

`git --version`

Hit `Enter`

If you get a version number as a response, move on to step 3. If you do not receive a response or receive an error,  then install [Git](https://git-scm.com/), by downloading and running the installer. If you aren't planning on using Git frequently, you can hit the `next` button each time until the `install` button appears, then hit `install`

Once it is installed, you must edit the PATH. You can do this by 
 * Right-Click on `My Computer` or `Computer` icon on your desktop or in your start menu
 * Click `Propeties`
 * Click on `Advanced System Settings`
 * Click on `Environment Variables`
 * Under `System variables`, look for the variable named `Path` and click `Edit...`
 * If there is text in the text box, move to the end and add a semicolon followed by the path to Git:

`;C:\Program Files\Git\`

 * Hit `okay` `okay` `apply` and `okay`
Once installed, in `command prompt` input:

`git --version`

Hit `Enter`

to make sure git is installed.

## Step 3: Download the metaMMA files
Open a command prompt. Make sure it has opened in your home directory (usually `C:\Users\YOUR_USERNAME\`) and input:

`mkdir .metaMMA`

Hit `Enter`

`cd .metaMMA/`

Hit `Enter`

`git clone https://github.com/metaMMA/metaMMA.git`

Hit `Enter`

## Step 4: Update information about your setup
 * For more information about this file check out [[user_info.py Help]]

Open `user_info.py` in your favorite text editor (notepad.exe works well). The file will be in `C:\Users\YOUR_USERNAME\.metaMMA\`

Update all of the information and save.

To check that user_info.py has been properly updated, in the command prompt input:

`py -3 user_info.py`

Hit `Enter`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix.

If you made a mistake in the user_info.py file, open the file in a text editor to make the necessary corrections. In the command prompt input:

`py -3 user_info.py`

Hit `Enter`

to make sure the errors have been corrected.

## Step 5: Run the set-up scripts
In the command prompt input:

`py -3 setup.py`

Hit `Enter`

`py -3 meta.py`

Hit `Enter`

`py -3 mover.py`

Hit `Enter`

`py -3 updater.py`

Hit `Enter`

NOTE: setup.py will run for up to 25 seconds per MMA promotion on the first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running any of the four previous commands, please copy the message and open an [new issue](https://github.com/metaMMA/metaMMA/issues) on github. If you don't have a github account, you can [easily join](https://github.com/join). Or if you must, you can [send an email](mailto:metaMMAproject@gmail.com) with attached log file to `metaMMAproject@gmail.com`

## Step 6: Set-up the script automation
In command prompt input:

`python.exe`

Hit `Enter`

`import os, sys`

Hit `Enter`

`os.path.dirname(sys.executable)`

Hit `Enter`

The output is the location of python3. You will need this for later in this step. Type:

`Ctrl+z`

Hit `Enter` to exit python

In the instructions below, if you see `YOUR_USERNAME`, replace it with your actual username. Go to the `start menu` and type in `Task Scheduler` and open the program.

### mover.py task (this is necessary for the program to work)
***
On the right side, click `Create Task...`

On the `General` tab, name the task `mover` and add `mover` to description box. Then click `Run whether user is logged on or not`

Click `Do not store password`

Click on the `Triggers` tab, and click `New...`

Click `Daily`

Next to `Start` change the time to `12:00:00 AM`

Click `Repeat task every...` and change to `5 minutes`

Next to `for duration of` click `Indefinitely`

Click `Actions` tab, then click `New...`

Under `Program/script` input the path to python found earlier

Next to `Add arguments (optional):` add the path to the metaMMA script. It should be `"C:\Users\YOUR_USERNAME\.metaMMA\mover.py"` (make sure it is wrapped in quotation marks)

Click `ok` and `ok`

We will repeat most of these steps for both `meta.py` and `updater.py`

### meta.py task (this is necessary for the program to work)
***
On the right side, click `Create Task...`

On the `General` tab, name the task `meta` and add `meta` to description box. Then click `Run whether user is logged on or not`

Click `Do not store password`

Click on the `Triggers` tab, and click `New...`

Click `Daily`

Next to `Start` change the time to `12:01:00 AM`

Click `Actions` tab, then click `New...`

Under `Program/script` input the path to python found earlier

Next to `Add arguments (optional):` add the path to the metaMMA script. It should be `"C:\Users\YOUR_USERNAME\.metaMMA\meta.py"` (make sure it is wrapped in quotation marks)

Click `ok` and `ok`

### updater.py task (this is highly recommended, but not necessary for the program to work)
***
On the right side, click `Create Task...`

On the `General` tab, name the task `updater` and add `updater` to description box. Then click `Run whether user is logged on or not`

Click `Do not store password`

Click on the `Triggers` tab, and click `New...`

Click `Daily`

Next to `Start` change the time to `02:01:00 PM`

Click `Actions` tab, then click `New...`

Under `Program/script` input the path to python found earlier

Next to `Add arguments (optional):` add the path to the metaMMA script. It should be `"C:\Users\YOUR_USERNAME\.metaMMA\updater.py"` (make sure it is wrapped in quotation marks)

Click `ok` and `ok`

## Step 7
If you don't read and understand the first two [[FAQ]]s, you're gonna have a bad time.