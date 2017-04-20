## Step 1: Install Python 3.0+
Check if you already have Python 3.0+ installed. Open a terminal and input:

`which -a python3`

Hit `Enter`

If you do not receive a response, then follow the instruction [found here](http://docs.python-guide.org/en/latest/starting/install3/osx/). Once it's installed in the terminal input:

`which -a python3`

Hit `Enter`

to make sure it has been installed.

## Step 2: Install Git and download the files
Check if you already have Git installed. Open a terminal and input:

`which -a git`

Hit `Enter`

If you do not receive a response, download and install from [link](https://git-scm.com/download/mac). Once it's installed in the terminal input:

`which -a git`

Hit `Enter`

to make sure it has been installed.

## Step 3: Download the program files
Open a terminal. Make sure it has opened in your home directory (usually `/Users/YOUR_USERNAME/`) and input:

`mkdir .metaMMA`

Hit `Enter`

`cd .metaMMA/`

Hit `Enter`

`git clone https://github.com/metaMMA/metaMMA.git`

Hit `Enter`

## Step 4: Update information about your setup
 * For more information about this file check out [[user_info.py Help]]

Open `user_info.py` in your favorite text editor. The file will be in `Users/YOUR_USERNAME/.metaMMA/`.

Update all of the information and save.

To check that user_info.py has been properly updated, in the terminal input:

`python3 user_info.py`

Hit `Enter`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix.

If you made a mistake in the user_info.py file, open the file in a text editor to make the necessary corrections. In the terminal input:

`python3 user_info.py`

Hit `Enter`

to make sure the errors have been corrected.

## Step 5: Run the set-up script
In the terminal input:

`python3 setup.py`

Hit `Enter`

`python3 meta.py`

Hit `Enter`

`python3 mover.py`

Hit `Enter`

`python3 updater.py`

Hit `Enter`

NOTE: setup.py will run for up to 25 seconds per MMA promotion on the first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running any of the four previous commands, please copy the message and open an [new issue](https://github.com/metaMMA/metaMMA/issues) on github. If you don't have a github account, you can [easily join](https://github.com/join). Or if you must, you can [send an email](mailto:metaMMAproject@gmail.com) with attached log file to `metaMMAproject@gmail.com`

## Step 6: Set-up the script automation
Input:

`which python3`

Hit `Enter`

The output is the location of python3. You will need this for the next step. 
Replace `/usr/bin/python3` below with the output from `which python3`
Replace `YOUR_USERNAME` with your username.

In the terminal input:

`export EDITOR=nano`

Hit `Enter`

`crontab -e`

Hit `Enter`

If this is the first time opening crontab, you can select a default text editor (nano is the easiest).
It will look like [this](https://www.howtogeek.com/wp-content/uploads/2011/12/2011-12-22-14h26_41.png)

Press the `down` arrow to move the the very bottom of the document. Input:

`1 0 * * * /usr/bin/python3 /Users/YOUR_USERNAME/.metaMMA/meta.py`

`*/5 * * * * /usr/bin/python3 /Users/YOUR_USERNAME/.metaMMA/mover.py`

`1 14 * * * /usr/bin/python3 /Users/YOUR_USERNAME/.metaMMA/updater.py`

 * Note: the first two lines above are necessary for the program to work, and the third line is highly recommended, but not necessary. 

Then input (if using nano):

`ctrl+x` Hit `Enter` to save the changes, then `y` and Hit `Enter` to confirm and exit.

## Step 7
If you don't read and understand the first two [[FAQ]]s, you're gonna have a bad time.