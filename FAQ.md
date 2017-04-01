# FAQ
***
## Why did metaMMA copy and rename the wrong video file?

 It is very important that video files matching the naming style of the event are not placed in your `done_dir` 
Files, such as `UFC 165: Jones vs. Gustafsson Weigh-ins` will be copied and renamed because it matches 

`UFC 165: Jones vs. Gustafsson` If you are using an RSS feed to download the files, it is best to use [regex](http://www.regular-expressions.info/tutorial.html) to exclude certain files from being moved to your `done_dir` in your torrent downloading program.
***
## Do you have any suggested regex patterns to use?

For a UFC RSS feed, try adding the following to the exclusions `(Weigh-In|dana|breakdown|the\sfly|inside|road|vlog|Now|countdown|history|post-fight|press.conference|greatest.fighters)`
***
## Which MMA promotions work with this program?

As of v0.3 (alphabetically)
 * Bellator MMA
 * Glory (kickboxing)
 * Invicta FC
 * LFA (Legacy Fighting Alliance)
 * One Championship
 * Titan FC
 * UFC (Ultimate Fighting Championship)
 * WSOF (World Series of Fighting)
***
## Can this be used with KODI?

We plan to add support for KODI, if possible.
***
## Can this be used to gather meta-data for other MMA promotions?

We plan on adding support for additional MMA promotions. Due to the format of the data available at the moment, some promotions can not be added. Feel free to [email](mailto:metaMMAproject@gmail.com) suggestions to `metaMMAproject@gmail.com`
***
## Why are the posters for the some MMA events generic and not the official poster?

Currently there are no reliable sources of event posters for some of the promotions (e.g. Bellator). Poster images must be available in the same place on the morning of the event. If you know of a reliable online source of official  events posters, feel free to [email a link](mailto:metaMMAproject@gmail.com) to `metaMMAproject@gmail.com`
***
