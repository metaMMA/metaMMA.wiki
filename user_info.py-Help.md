# Variable names and defintions

### `MMA`
 * Two possible values. `0` or `1`.
 * If you want all MMA events placed in [one directory](https://raw.githubusercontent.com/metaMMA/metaMMA/master/github_images/varMMA1.png), it should look like `MMA = 1`
 * If you want each MMA event placed in it's [own promotion directory](https://raw.githubusercontent.com/metaMMA/metaMMA/master/github_images/varMMA0.png), it should look like `MMA = 0`

### `mma_destination`
 * This is the path to the directory that will contain all MMA event files and directories.
 * `mma_destination` is set to `/mnt/2.0TB/MMA/` in both the `MMA = 1` [example](https://raw.githubusercontent.com/metaMMA/metaMMA/master/github_images/varMMA1.png), and the `MMA = 0` [example](https://raw.githubusercontent.com/metaMMA/metaMMA/master/github_images/varMMA0.png)
 * Linux example `mma_destinaion = '/mnt/2.0TB/MMA/'`
 * macOS example `mma_destination = '/Users/username/Videos/MMA/'`
 * Windows example `mma_destination = 'C:\\Users\\username\\MMA\\'`
 * NOTE: All windows paths require a double backslash `\\`, in place of each single backslash `\`

### `MMA_PROMOTION_NAME_HERE` x 8
 * As of version 0.3.13, there are 8 differrent MMA promotions available.
 * If you would like this program attempt to scrape metadata for a promotion, change it's variable to `1`, otherwise leave it `0`
 * Example `UFC = 1`

### `MMA_PROMOTION_HERE_destination` x 8
 * If you changed `MMA = 1`, then you can ignore these 8 variables.
 * If you changed `MMA = 0`, and you changed an `MMA_PROMOTION_NAME` variable to `1`, then you must update each path.
 * This is the path to the individual MMA promotion directory.
 * Directories for each event will be moved here, including the video files and metadata.
 * Each `MMA_PROMOTION_destination` path must be a [child](http://www.computerhope.com/jargon/p/parechil.htm) of `mma_destination`
 * Linux example `ufc_destination = '/mnt/2.0TB/MMA/UFC/'`
 * macOS example `'ufc_destination = '/Users/username/Videos/MMA/UFC/'`
 * Windows example `'C:\\Users\\username\\MMA\\UFC\\'`

### `tmp_dir`
 * This is a path to a directory that plex does not index/scan.
 * This directory must be on the same drive as you destination directories.
 * This directory must NOT be used by other programs (don't use any existing `tmp` directories)
 * Linux example `tmp_dir = '/mnt/2.0TB/MMAvideos/tmp/'`
 * macOS example `tmp_dir = '/Users/username/MMAvideos/tmp/'`
 * Windows example `tmp_dir = 'C:\\Users\\username\\MMAvideos\\tmp\\'`

### `done_dir`
 * This is the path to directory containing the completed MMA event video files.
 * Video files in progress must be in a separate directory and only moved to this location upon completion.
 * Files in this directory will be moved upon scanning by this program.
 * Linux example `done_dir = '/mnt/2.0TB/MMAdone/'`
 * macOS example `done_dir = '/Users/username/Videos/done/'`
 * Windows example `done_dir = 'C:\\Users\\username\\done\\'`

### `refresh_plex`
 * Two possible values. `0` or `1`.
 * If you are using this program with a Plex Media Server, change this the `refresh_plex = 1`
 * If you are not using this program with a Plex Media Server, change this the `refresh_plex = 0`
 * Note: You can use both Plex and KODI simultaneously 

### `plex_username`
 * This is the username used to login to your plex account.
 * Example `plex_username = 'AzureDiamond'`

### `plex_password`
 * This is the password that corresponds to your plex username.
 * Example `plex_password = 'hunter2'`

### `plex_ip`
 * This is the IP address of the computer/server that is running the plex media server software.
 * If you don't know the IP address you can find it.
 * Linux: open a terminal and enter `ip addr show` - it should be next to `inet`
 * Altenative linux: open a terminal and enter `hostname -I` - it should return the correct value.
 * macOS: See [link](http://lifehacker.com/5833108/how-to-find-your-local-and-external-ip-address)
 * Example `plex_ip = '192.168.255.255'`

### `refresh_kodi`
 * Two possible values. `0` or `1`.
 * If you are using this program with KODI, change this the `refresh_kodi = 1`
 * If you are not using this program with KODI, change this the `refresh_kodi = 0`
 * Note: You can use both Plex and KODI simultaneously 

### `mma_lib`
 * This is the name that you have given the library of MMA videos on your plex media server.
 * In [this image](https://raw.githubusercontent.com/metaMMA/metaMMA/master/github_images/plex_dashboard.png), it can be seen on the left side of the screen. It is named `MMA` and is shown below `Playlists` and above `Movies`
 * Example `mma_lib = 'MMA'`