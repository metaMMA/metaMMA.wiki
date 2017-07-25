## Why did metaMMA copy and rename the wrong video file?
It is very important that video files matching the naming style of the event are not placed in your [`done_dir`](https://github.com/metaMMA/metaMMA/wiki/user_info.py-Help#done_dir)

Files, such as `UFC 165: Jones vs. Gustafsson Best Highlights` will be copied and renamed because it matches 

`UFC 165: Jones vs. Gustafsson` 

metaMMA filters out common words (see below for a list) to prevent this from happening, but in rare instances some files can slip through. 
***
## How can I automate the downloading of MMA video files?
There are two ways to automate downloading. 1) using an RSS feed is the simplest, but often downloads duplicates of the same file and can break when a website uses CloudFlare/CAPTCHA. 2) using [FlexGet](https://flexget.com/) requires installing an additional program, but prevents duplicate downloads and can help with RSS issues related to CloudFlare/CAPTCHA.
***
## How can I automate downloads using an FlexGet?
Coming soon.
***
## How can I automate downloads using an RSS feed?
First, see "Broad-catching (RSS)" on [this chart](https://en.wikipedia.org/wiki/Comparison_of_BitTorrent_clients#Features_II) to determine if your client supports RSS. It is best to use [regex](http://www.regular-expressions.info/tutorial.html) exclusions in your torrent downloading program to exclude certain files from being moved to your [`done_dir`](https://github.com/metaMMA/metaMMA/wiki/user_info.py-Help#done_dir), as this can [cause the wrong files to be copied/renamed](https://github.com/metaMMA/metaMMA/wiki/FAQ#why-did-metamma-copy-and-rename-the-wrong-video-file).
***
## Do you have any suggested regex patterns to use?
For a UFC RSS feed, try adding the following to the exclusions 
`(weigh|embedded|dana|breakdown|the.fly|inside|road|vlog|now|countdown|history|post.fight|press.conference|preview|greatest.fighters|fame)`

For a One Championship RSS feed, try adding `preview` to the exclusions. There isn't a need to add regex exclusions for other promotionss, yet.
***
## Why is the metaMMA not working?
There are many reason why the program might not be working. First go to the `.MMA` directory. There should be 4 files, all ending in `.txt`. If there is a 5th file that ends with `.running`, check the creation time of the file. This file should only exist while the program is actively retrieving meta-data, updating the software or moving/renaming a file. The creation time should be no longer than 25 minutes or so (depending on speed of your hard drive). If it is older than 25 minutes, open `log.txt`, copy the log information for the last 24 hours and [create a new issue](https://github.com/metaMMA/metaMMA/issues) on github. If you don't have a github account, you can [easily join](https://github.com/join). Or if you must, you can email the log to `metaMMAproject@gmail.com`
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