## Step 1: Install Python 3.0+
 * Any version of Python 3.0+ is required. [Download](https://www.python.org/downloads/) and install python3 through the website. Otherwise follow the instruction below to determine if it already installed.

Check if you already have python3 installed. Open `command prompt` and input:

`python.exe`

If you get a response, type `Ctrl+z` and hit `Enter` to exit python.
If you do not receive a response or receive an error, then follow the instruction found here. [How to Install Python on Windows](https://www.howtogeek.com/197947/how-to-install-python-on-windows/)

## Step 2: Install GIT and download the files

Install [GIT](https://git-scm.com/), by downloading and running the installer. If you aren't planning on using Git frequently, you can hit the `next` button each time until the `install` button appears, then hit `install`

Open a command prompt. Make sure it has opened in your home directory (ususally C:\Users\username\) and input:

`mkdir .metaMMA`

`cd .metaMMA/`

`git clone https://github.com/metaMMA/metaMMA.git`

## Step 3: Update information about your setup
 * For more information about this file check out [[user_info.py Help]]

Open `user_info.py` in your favorite text editor (notepad.exe works well). The file will be in `C:\Users\YOUR_USERNAME\.metaMMA\`

Update all of the information and save.

To check that user_info.py has been properly updated, in the command prompt input:

`py -3 user_info.py`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix.

If you made a mistake in the user_info.py file, open the file in a text editor to make the necessary corrections. In the command prompt input:

`py -3 user_info.py`

to make sure the errors have been corrected.

## Step 4: Run the set-up script
In the command prompt input:

`py -3 setup.py` 

`py -3 meta.py` 

`py -3 mover.py` 

`py -3 updater.py` 

NOTE: setup.py will run for up to 25 seconds per MMA promotion on the first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running any of the four previous commands, please copy the message and open an 'issue' on this page or [send an email](mailto:metaMMAproject@gmail.com) to `metaMMAproject@gmail.com`

## Step 5: Set-up the script automation
In command prompt input:

`python.exe`

`import os, sys`

`os.path.dirname(sys.executable)`

The output is the location of python3. You will need this for the next step. 
Type:

`Ctrl+z` and hit `Enter` to exit python

Go to the start menu and type in `Task Scheduler` and open the program.

### mover.py task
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

Next to `Add arguments (optional):` add the path to the metaMMA script. It should be `"C:\Users\username\.metaMMA\mover.py"` (make sure it is wrapped in quotation marks)

Click `ok` and `ok`

We will repeat most of these steps for both `meta.py` and `updater.py`

### meta.py task
***
On the right side, click `Create Task...`

On the `General` tab, name the task `meta` and add `meta` to description box. Then click `Run whether user is logged on or not`

Click `Do not store password`

Click on the `Triggers` tab, and click `New...`

Click `Daily`

Next to `Start` change the time to `12:01:00 AM`

Click `Actions` tab, then click `New...`

Under `Program/script` input the path to python found earlier

Next to `Add arguments (optional):` add the path to the metaMMA script. It should be `"C:\Users\username\.metaMMA\meta.py"` (make sure it is wrapped in quotation marks)

Click `ok` and `ok`

### updater.py task
***
On the right side, click `Create Task...`

On the `General` tab, name the task `updater` and add `updater` to description box. Then click `Run whether user is logged on or not`

Click `Do not store password`

Click on the `Triggers` tab, and click `New...`

Click `Daily`

Next to `Start` change the time to `02:01:00 PM`

Click `Actions` tab, then click `New...`

Under `Program/script` input the path to python found earlier

Next to `Add arguments (optional):` add the path to the metaMMA script. It should be `"C:\Users\username\.metaMMA\updater.py"` (make sure it is wrapped in quotation marks)

Click `ok` and `ok`

## Step 7
If you don't read and understand the first two [[FAQ]]s, you're gonna have a bad time.