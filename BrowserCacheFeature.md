# Browser Cache Feature

FanFicFare now has the ability to read your Firefox, Chrome or Chromium based browser cache for _**fanfiction.net, fictionpress.com or ficbook.net stories only**_ instead of (or in addition to) going out to the servers for them.

The reason to do this is for when FFF is failing due to CloudFlare, but you can still see the story pages manually in your browser.

This feature has been tested on Firefox and Chrome browsers on Windows, Mac and Linux.  Users report it works with Chromium-based browsers Vivaldi and Microsoft Edge and Firefox-based browser Waterfox.

It has also been shown to work with the cache created by [the FanFictionDownloader program](https://www.fanfictiondownloader.net) on Windows and Mac.  See [[FanFictionDownloader section below|BrowserCacheFeature#fanfictiondownloader]] for more details, including finding the cache location.

To use this: 
1. Figure out where your browser cache directory is and in `personal.ini` (see [INI File page](https://github.com/JimmXinu/FanFicFare/wiki/INI-File#ini-file-location]) for location) set `browser_cache_path` under `[defaults]`.  Many browsers will tell you your cache location if you enter `about:cache` into the address bar.  There are additional suggestions listed below.
1. Set `use_browser_cache:true` under `[www.fanfiction.net]`.
1. Navigate in your browser to chapter 1 of the the story you want to download.
1. Click the cover image thumbnail to see the bigger version--if you care about covers.
1. Click the author link once if you care about _not_ getting the author image as cover.
1. Click through all the chapters of the story.  Or, if you are updating an existing story, click the first and last chapters (or all new chapters).  Also see the section below about [WebToEpub](#WebToEpub).
1. Download story in FanFicFare as normal.  There will be a delay as FFF starts to read your browser cache.

### Notes:
- It has been common lately (writing in Feb 2021) for fanfiction.net update emails to arrive _before_ the update has been processed on all fanfiction.net's servers.  I recommend waiting an hour or so after receiving an update email before trying to update the story in FFF, even with Browser Cache.  
- Browser Cache reads _what is in your browser's cache_ and uses `browser_cache_age_limit` to determine when a page is too old (default: 4 hours)--_not_ the cache max-age given by the server (typically 15 minutes).  If you viewed a story recently, but before an update, your cache may well contain an out-dated version.
- Most browsers allow you to 'force reload' a page by holding the shift or control key while clicking or pressing reload(aka refresh).  Which exactly varies by browser--Google will be able to tell you.  This will update the browser cache for that page.
- FanFicFare reads your browser cache _once_ when it starts downloading.  Trying to click through chapters in your browser after starting the download won't help.
- You _can_ use this with multiple stories at a time, just remember that `browser_cache_age_limit` applies.
- If you are a fan of the `check_next_chapter` feature, you can view a chapter one number higher by manually editing the address in the address bar.

## Browser Cache Settings

### defaults.ini settings:
Copy what you need from `defaults.ini` to `personal.ini`.
```
[defaults]
## As a work around for certain sites blocking automated downloads,
## FFF now offers the ability to look for pages in your Chrome(or
## Chromium-derived) or Firefox browser's cache.  Requires both
## use_browser_cache:true and browser_cache_path to be set.
##
## browser_cache_path needs to be set to the location of YOUR browser
## cache.  Here are a few examples for different OS.  Note that all
## have YOUR user name in them somewhere as well as a Profile name,
## frequently Default.  Make sure you have personalized (and
## uncommented) ONE browser_cache_path setting.  Also note that Chrome
## browsers added an additional directory level, 'Cache_Data', in
## early 2022.

## Note also that browser_cache_path goes under [defaults] because
## browser cache is read once and shared between all downloads for
## performance.

## Further note that there is a time cost to first reading the browser
## cache on each download session (not Calibre session)

## windows:
### Chrome:
#browser_cache_path:C:\Users\YourUser\AppData\Local\Google\Chrome\User Data\Default\Cache\Cache_Data
#browser_cache_path:C:\Users\YourUser\AppData\Local\Google\Chrome\User Data\Profile 1\Cache\Cache_Data
### Firefox
#browser_cache_path:C:\Users\YourUser\AppData\Local\Mozilla\Firefox\Profiles\ZjwI7Fo4.default\cache2

## mac:
### Chrome:
#browser_cache_path:/Users/your.user/Library/Caches/Google/Chrome/Default/Cache/Cache_Data
#browser_cache_path:/Users/your.user/Library/Caches/Google/Chrome/Profile 2/Cache/Cache_Data
### Firefox
#browser_cache_path:/Users/your.user/Library/Caches/Firefox/Profiles/43fkezvc.default-release/cache2

## linux:
### Chrome:
#browser_cache_path:/home/youruser/.cache/google-chrome/Default/Cache/Cache_Data
#browser_cache_path:/home/youruser/.cache/google-chrome/Profile 1/Cache/Cache_Data
### Firefox
#browser_cache_path:/home/youruser/.cache/mozilla/firefox/dk4o1y83.default-release/cache2

## It's common for browser cached files to be kept for several hours
## or more.  You can limit the age of cached files FFF will use from
## browser_cache_path with browser_cache_age_limit.  Only cached files
## that were downloaded within 'browser_cache_age_limit' hours will be
## used.  If set to -1, all cached files will be used.
browser_cache_age_limit:4.0
```
### Further Settings:
```
[www.fanfiction.net]

## browser cache will only be used if use_browser_cache:true and ONLY
## for fanfiction.net right now.  Requires a browser_cache_path set in
## [defaults].
use_browser_cache:true

## use_browser_cache_only:true prevents FFF from falling through to
## request from the server when a page isn't in the browser cache.
## You can turn this on to be sure you're only using the browser
## cache.
#use_browser_cache_only:false

## Pre-existing ffnet INI settings you might want to think about
## changing with use_browser_cache:

## If you want covers to work correctly with use_browser_cache, you'll
## need to click the cover image at least once for each story.  Or
## turn cover off.
never_make_cover:true

## If you want skip_author_cover to work correctly with
## use_browser_cache, you'll need to click the author page at least
## once for each story.  Or turn skip_author_cover off.
##
## From defaults.ini:
## April 2015, ffnet changed their story and user pictures urls to be
## the same.  Now the only way to know if the story image is really
## the author image is to go get the author image and check.
skip_author_cover:false

## If you turned this on before, you probably want it off while using
## browser cache.
##
## From defaults.ini:
## ffnet used to have a tendency to send out update notices in email
## before all their servers were showing the update on the first
## chapter.  It generates another server request and doesn't seem to
## be needed lately, so now default it to off.
check_next_chapter:false
```
## WebToEpub 
The WebToEpub ([Chrome](https://chrome.google.com/webstore/detail/webtoepub/akiljllkbielkidmammnifcnibaigelm?hl=en) | [FireFox](https://addons.mozilla.org/en-US/firefox/addon/webtoepub-for-baka-tsuki/)) browser add-on is an excellent tool and can be used to download epubs from several sites, albeit without FanFicFare's focus on parsing metadata and Calibre integration.

WebToEpub can also be used to spin through the chapters for you to load them into the browser can while it generates it's epub (the button is 'Pack EPUB').

If WebToEpub gets 'stuck' while downloading chapters, you can manually click through few fanfiction.net pages in another tab (likely seeing a Captcha) and that will frequently allow it to continue.

## FanFictionDownloader
[FanFictionDownloader](https://www.fanfictiondownloader.net) is a long standing tool for downloading fanfiction stories for different sites, including fanfiction.net and fictionpress.com, that runs on Windows, Mac and Linux (I couldn't get 0.9.4 to run on Ubuntu 21.04 or 20.04, but I honestly didn't try very hard).

FanFictionDownloader includes a Chromium browser engine that it uses to fetch pages, which writes the same kind of cache as Chrome.  This lets FanFicFare use that cache exactly the same as normal browsers as described above.

For me, FanFictionDownloader kept its cache at the following locations (replacing YourUser with your user name):
- Windows: `C:\Users\YourUser\AppData\Local\fanficdownloader\cache\QtWebEngine\Default\Cache`
- Mac: `/Users/YourUser/Library/Caches/fanficdownloader/QtWebEngine/Default/Cache`

   Note: Newer versions of FanFictionDownLoader might also add `/Cache_Data` to the cache directory.  As of Jan 2022, there wasn't a new FanFictionDownLoader version yet.

FYI, FanFicFare used to _also_ be named FanFictionDownLoader or fanficdownloader before being renamed. FanFictionDownloader.net had that name first. There's never been any relation but similarity of purpose between the two.
