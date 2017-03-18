## Step 1: Install Python 3 (any version)
 * Any version of python3 is required. [Download](https://www.python.org/downloads/) and install python3 through the website. Otherwise follow the instruction below to determine if it already installed.
***
Check if you already have python3 installed. Open a terminal and input:

`which -a python3`

If you do not receive a response, then follow the instruction found here. [Installing Python 3 on Mac OS X](http://docs.python-guide.org/en/latest/starting/install3/osx/)

## Step 2: Install GIT and download the files
 * The files can be stored anywhere on your machine, the following is just a suggestion. You will need the location of the stored files for step 5. 
***
Install [GIT](https://git-scm.com/)

Open a terminal and input:

`mkdir .MMAmeta`

`cd .MMAmeta/`

`git clone https://github.com/MMAmeta/MMAmeta.git`

## Step 3: Update information about your setup
 * For more information about this file check out [[User Info Help]]

Open `user_info.py` in your favorite text editor. The file will be in `Users/YOUR_USERNAME/.MMAmeta/`.

Update all of the information and save.

Protect the file that will contain your plex login credentials. In the terminal input:

`sudo chown root:root user_info.py`

`sudo chmod 700 user_info.py`

To check that user_info.py has been properly updated, in the terminal input:

`python3 user_info.py`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix.

If you made a mistake in the user_info.py file, you can edit by retaking ownership of the file. In the terminal input:

`sudo chown YOUR_USERNAME:YOUR_USERNAME user_info.py`

then open the file in a text editor to make the necessary corrections. Afterwards, protect the file again. In the terminal input:

`sudo chown root:root user_info.py`

## Step 4: Run the set-up scripts
***
In the terminal input:

`python3 UFC.py` 

NOTE: UFC.py will run for up to 6 minutes on this first run, because it has a delay built in to prevent overloading servers with requests.

If, and only if, you changed the `bellator` variable to `1` in step 3, then input:

`python3 Bellator.py` 

NOTE: Bellator.py will run for up to 6 minutes on this first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running either of the two previous commands, please copy the message and open an 'issue' on this page or email it to me.

## Step 5: Set-up the script automation
***
In the terminal input:

`which -a python3`

The output is the location of python3. You will need this for the next step. In the terminal input:

`crontab -e`

Press the `down` arrow to move the the bottom of the document. Input:

`*/21 0-4 * * * /usr/bin/python3 /Users/USERNAME_HERE/.MMAmeta/UFC.py`

`*/5 * * * * /usr/bin/python3 /Users/USERNAME_HERE/.MMAmeta/UFCmover.py`

`*/26 0-4 * * * /usr/bin/python3 /Users/USERNAME_HERE/.MMAmeta/Bellator.py`

`*/6 * * * * /usr/bin/python3 /Users/USERNAME_HERE/.MMAmeta/BellatorMover.py`

Replace `/usr/bin/python3` with the output from `which python3`

Replace `USERNAME_HERE` with your username. Then in the terminal input:

If you installed to a different location than the one specified in step 2, replace `/Users/USERNAME_HERE/` with that location.