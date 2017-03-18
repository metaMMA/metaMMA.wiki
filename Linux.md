# How to follow these Instructions
1. Go to step 1.
2. Under this step, find your operating system and follow the instructions.
3. Under the next step, find your operating system and follow the instructions.
4. Repeat until you reach the end. Skip any unnecessary steps.


## Step 1: Install Python 3 (any version)
 * Any version of python3 is required. [Download](https://www.python.org/downloads/) and install python3 through the website, or find your OS below.

### Debian/*Ubuntu/Mint
***
Check if you already have python3 installed. Open a terminal and input:

`which python3`

If you do not receive a response, then input:

`sudo apt-get install python3`

### Other GNU/Linux Distributions
Will add instructions in the future, if needed.

## Step 2: Download the files
 * The files can be stored anywhere on your machine, the following is just a suggestion. You will need the location of the stored files for step 5. 

### Debian/*Ubuntu/Mint
***
Open a terminal and input:

`mkdir .MMAmeta`

`cd .MMAmeta/`

`git clone https://github.com/MMAmeta/MMAmeta.git`

### Other GNU/Linux Distributions
Will add instructions in the future, if needed.

## Step 3: Update information about your setup
 * For more information about this file check out [[User Info Help]]
### Debian/*Ubuntu/Mint
***
Protect the file that will contain your plex login credentials. Input:

`sudo chown root:root user_info.py`

`sudo chmod 700 user_info.py`

Open `user_info.py` in your favorite text editor. We will use nano.

`sudo nano user_info.py` 

Update all of the information. Then input:

`ctrl+x`

then

`y`

and hit `enter` to exit. To check that user_info.py has been properly updated, input:

`python3 user_info.py`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix.

### Other GNU/Linux Distributions
Will add instructions in the future, if needed.

## Step 4: Run the set-up scripts
### Debian/*Ubuntu/Mint
***
Input:

`python3 UFC.py` 

NOTE: UFC.py will run for up to 6 minutes on this first run, because it has a delay built in to prevent overloading servers with requests.

If, and only if, you changed the `bellator` variable to `1` in step 3, then input:

`python3 Bellator.py` 

NOTE: Bellator.py will run for up to 6 minutes on this first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running either of the two previous commands, please copy the message and open an 'issue' on this page or email it to me.

### Other GNU/Linux Distributions
Will add instructions in the future, if needed.

## Step 5: Set-up the script automation
### Debian/*Ubuntu/Mint
***
Input:

`which python3`

The output is the location of python3. You will need this for the next step. Input:

`crontab -e`

Press the `down` arrow to move the the bottom of the document. Input:

`*/21 0-4 * * * /usr/bin/python3 /home/USERNAME_HERE/.MMAmeta/UFC.py`

`*/5 * * * * /usr/bin/python3 /home/USERNAME_HERE/.MMAmeta/UFCmover.py`

`*/26 0-4 * * * /usr/bin/python3 /home/USERNAME_HERE/.MMAmeta/Bellator.py`

`*/6 * * * * /usr/bin/python3 /home/USERNAME_HERE/.MMAmeta/BellatorMover.py`

Replace `/usr/bin/python3` with the output from `which python3`

Replace `USERNAME_HERE` with your username. Then input:

`ctrl+x`

then

`y`

and hit `enter` to exit.

If you installed to a different location than the one specified in step 2, replace `/home/USERNAME_HERE/` with that location.