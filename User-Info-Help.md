## This page explains in more detail the variables found in user_info.py.
`windows = 2`

If you are using windows as your operating system, change the variable from `2` to `1`. If you are not using windows as your operating system, change the variable from `2` to `0`.
***
`linux = 2`

If you are using GNU/Linux as your operating system, change the variable from "`2` to `1`. If you are not using GNU/Linux as your operating system, change the variable from `2` to `0`.
***
`mac = 2`

If you are using macOS as your operating system, change the variable from `2` to `1`. If you are not using macOS as your operating system, change the variable from `2` to `0`.
***
`bellator = 0`

If you want metaMMA to find meta-data and move video files associated with Bellator, change this variable to `1`. Otherwise, leave this variable as `0` and do not change `b_destination`
***
`b_destination = '/media/QQQ/Bellator'`

If the variable named `bellator` has not been changed to `1`, then leave this line as it is. Otherwise, change this directory to the location where the Bellator event directories should be saved. Example: `C:\Media\MMA\Bellator\` or `/mnt/4TB/MMA/Bellator/` or `/Users/username/Videos/MMA/Bellator/`
***
`linux_username = 'userQQQ'`

If using windows or mac, this line will not be changed. Leave this line as it is. Otherwise, change this to your username. This is used to specify directory locations beginning with `/home/USERNAME_HERE/`
***
`mac_username = 'userQQQ'`

If using windows or linux, this line will not be changed. Leave this line as it is. Otherwise, change this to your username. This is used to specify directory locations beginning with `/Users/USERNAME_HERE/`
***
`ufc_destination = '/media/QQQ/UFC/'`

Change this directory to the location where the UFC event directories should be saved. Example: `C:\Media\MMA\UFC\` or `/mnt/4TB/MMA/UFC/` or `/Users/username/Videos/MMA/UFC/`
***
`tmp_dir = '/media/QQQ/tmp/'`

Change this directory to a location on the SAME hard drive as `ufc_destination`, but is not scraped/indexed by plex. This will be used to remove the MMA video files from plex, so they will be properly refreshed. Example: `C:\tmp\` or `/mnt/4TB/tmp/` or `/Users/username/Videos/tmp/`
***
`done_dir = '/media/QQQ/done/'`

Change this directory to the location where your downloads are moved to once they are complete. metaMMA will look here for the MMA video files that will be renamed and copied to the destination location that plex scrapes/indexes.
***
`plex_username = 'QQQ'`

Change this to your plex username that you use to log in. This is used to obtain a "plex token" that is used to refresh your plex library after additional MMA video files are added/copied.
***
`plex_password = 'QQQ'`

Change this to the password that you use to log in to plex. This is used to obtain a "plex token" that is used to refresh your plex library after additional MMA video files are added/copied.
***
`plex_ip = '192.168.QQQ.QQQ'`

Change this to the local ip address of the computer/server running the plex media server application. See this [web page](http://www.wikihow.com/Check-the-IP-Address-in-Linux), if you don't know how to find it. This is used to refresh your plex library after additional MMA video files are added/copied.
***
`mma_lib = 'QQQ'`

Change this to the name of the plex library that scans for MMA videos. It can be found on the left menu bar, under "Libraries" on the GUI of your plex media server. This is used to refresh your plex library after additional MMA video files are added/copied.
