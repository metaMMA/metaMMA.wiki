## Step 1: Install Python 3.0+
Check if you already have Python 3.0+ installed. Open a terminal and input:

`which -a python3`

If you do not receive a response, then follow the instruction found here. [Installing Python 3 on Mac OS X](http://docs.python-guide.org/en/latest/starting/install3/osx/). [Download link](https://www.python.org/downloads/). Once it's installed in the terminal input:

`which -a python3`

to make sure it has been installed.

## Step 2: Install Git and download the files
Check if you already have Git installed. Open a terminal and input:

`which -a git`

If you do not receive a response, download and install from [link](https://git-scm.com/download/mac). Once it's installed in the terminal input:

`which -a git`

to make sure it has been installed.

## Step 3: Download the program files
Open a terminal. Make sure it has opened in your home directory (usually /Users/username/) and input:

`mkdir .metaMMA`

`cd .metaMMA/`

`git clone https://github.com/metaMMA/metaMMA.git`

## Step 4: Update information about your setup
 * For more information about this file check out [[user_info.py Help]]

Open `user_info.py` in your favorite text editor. The file will be in `Users/YOUR_USERNAME/.metaMMA/`.

Update all of the information and save.

To check that user_info.py has been properly updated, in the terminal input:

`python3 user_info.py`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix.

If you made a mistake in the user_info.py file, open the file in a text editor to make the necessary corrections. In the terminal input:

`python3 user_info.py`

to make sure the errors have been corrected.

## Step 5: Run the set-up script
In the terminal input:

`python3 setup.py` 

`python3 meta.py` 

`python3 mover.py` 

`python3 updater.py` 

NOTE: setup.py will run for up to 25 seconds per MMA promotion on the first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running any of the four previous commands, please copy the message and open an 'issue' on this page or [send an email](mailto:metaMMAproject@gmail.com) to `metaMMAproject@gmail.com`

## Step 6: Set-up the script automation
Input:

`which python3`

The output is the location of python3. You will need this for the next step. 
Replace `/usr/bin/python3` below with the output from `which python3`
Replace `USERNAME_HERE` with your username.

In the terminal input:

`export EDITOR=nano`

`crontab -e`

If this is the first time opening crontab, you can select a default text editor (nano is the easiest).
It will look like [this](https://www.howtogeek.com/wp-content/uploads/2011/12/2011-12-22-14h26_41.png)

Press the `down` arrow to move the the very bottom of the document. Input:

`1 0 * * * /usr/bin/python3 /Users/USERNAME_HERE/.metaMMA/meta.py`

`*/5 * * * * /usr/bin/python3 /Users/USERNAME_HERE/.metaMMA/mover.py`

`1 14 * * * /usr/bin/python3 /Users/USERNAME_HERE/.metaMMA/updater.py`

Then input (if using nano):

`ctrl+x`

to save the changes, then

`y`

and hit `enter` to confirm and exit.

## Step 7
If you don't read and understand the first two [[FAQ]]s, you're gonna have a bad time.