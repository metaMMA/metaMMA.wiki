## Why did metaMMA copy and rename the wrong video file?
It is very important that video files matching the naming style of the event are not placed in your [`done_dir`](https://github.com/metaMMA/metaMMA/wiki/user_info.py-Help#done_dir)

Files, such as `UFC 165: Jones vs. Gustafsson Best Highlights` will be copied and renamed because it matches 

`UFC 165: Jones vs. Gustafsson` 

metaMMA filters out common words (see below for a list) to prevent this from happening, but in rare instances some files can slip through. If you are using an RSS feed to download the files, it is best to use [regex](http://www.regular-expressions.info/tutorial.html) exclusions in your torrent downloading program to exclude certain files from being moved to your [`done_dir`](https://github.com/metaMMA/metaMMA/wiki/user_info.py-Help#done_dir)
***
## Do you have any suggested regex patterns to use?
For a UFC RSS feed, try adding the following to the exclusions `(Weigh-In|dana|breakdown|the.fly|inside|road|vlog|Now|countdown|history|post.fight|press.conference|greatest.fighters)`
For a One Championship RSS feed, try adding `preview` to the exclusions. There isn't a need to add regex exclusions for other promos, yet.
***
## Which MMA promotions work with this program?
As of v0.3.13 (alphabetically)
 * Bellator MMA
 * Glory (kickboxing)
 * Invicta FC
 * LFA (Legacy Fighting Alliance)
 * One Championship
 * Titan FC
 * UFC (Ultimate Fighting Championship)
 * WSOF (World Series of Fighting)
***
## Can this be used to gather meta-data for other MMA promotions?
We plan on adding support for additional MMA promotions. Due to the format of the data available at the moment, some promotions can not be added. Feel free to [email](mailto:metaMMAproject@gmail.com) suggestions to `metaMMAproject@gmail.com`
***
## Why are the posters for the some MMA events generic and not the official poster?
Currently there are no reliable sources of event posters for some of the promotions (e.g. Bellator). Poster images must be available in the same place on the morning of the event. If you know of a reliable online source of official  events posters, feel free to [email](mailto:metaMMAproject@gmail.com) a link to `metaMMAproject@gmail.com`