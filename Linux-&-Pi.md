## Step 1: Install Python 3.0+
Check if you already have python3 installed. Open a terminal and input:

`which python3`

If you do not receive a response, then input:

`sudo apt-get install python3`

## Step 2: Install Git
Check if you already have Git installed. Open a terminal and input:

`which git`

If you do not receive a response, then input:

`sudo apt-get install git-all`

## Step 3: Download the files
Open a terminal. Make sure it has opened in your home directory (usually `/home/USERNAME_HERE/`) and input:

`mkdir .metaMMA`

`cd .metaMMA/`

`git clone https://github.com/metaMMA/metaMMA.git`

## Step 4: Update information about your setup
 * For more information about this file check out [[user_info.py Help]]

Open `user_info.py` in your favorite text editor. We will use nano.

`sudo nano user_info.py` 

Update all of the information. To exit, save and confirm in nano, input:

`Ctrl+x` then `y` Hit `Enter`

 To check that user_info.py has been properly updated, input:

`python3 user_info.py`

It will return nothing if everything is formatted correctly, or return an error message with instructions on how to fix. Fix any error, and test to make sure they have been corrected.

`python3 user_info.py`

## Step 5: Run the set-up script
Input:

`python3 setup.py`

`python3 meta.py` 

`python3 mover.py` 

`python3 updater.py`  

NOTE: setup.py will run for up to 25 seconds per MMA promotion on the first run, because it has a delay built in to prevent overloading servers with requests.

If you receive an error message while running any of the four previous commands, please copy the message and open an [new issue](https://github.com/metaMMA/metaMMA/issues) on github. If you don't have a github account, you can [easily join](https://github.com/join). Or if you must, you can [send an email](mailto:metaMMAproject@gmail.com) with attached log file to `metaMMAproject@gmail.com`

## Step 6: Set-up the script automation
Input:

`which python3`

The output is the location of python3. You will need this for the next step. 
Replace `/usr/bin/python3` below with the output from `which python3`
Replace `USERNAME_HERE` with your username.

Input:

`crontab -e`

If this is the first time opening crontab, you can select a default text editor (nano is the easiest).
It will look like [this](https://www.howtogeek.com/wp-content/uploads/2011/12/2011-12-22-14h26_41.png)

Press the `down` arrow to move the the very bottom of the document. Input:

`1 0 * * * /usr/bin/python3 /home/USERNAME_HERE/.metaMMA/meta.py`

`*/5 * * * * /usr/bin/python3 /home/USERNAME_HERE/.metaMMA/mover.py`

`1 14 * * * /usr/bin/python3 /home/USERNAME_HERE/.metaMMA/updater.py`

 * Note: the first two lines above are necessary for the program to work, and the third line is highly recommended, but not necessary.

Then input (if using nano):

`Ctrl+x` then `y` Hit `Enter` to exit, save and confirm.


## Step 7
If you don't read and understand the first two [[FAQ]]s, you're gonna have a bad time.