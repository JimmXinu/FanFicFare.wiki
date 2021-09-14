# Batch Downloading using FanfictionDownloader and FanFicFare Browser Cache Feature

This is another way to work around [CloudFlare and FanFiction.net issues](https://github.com/JimmXinu/FanFicFare/issues/703) using FanFicFare's [Browser Cache Feature]
and the separate download tool [FanfictionDownloader].  It works by using [FanfictionDownloader]'s browser cache.

This document was written by [LoisGNS](https://github.com/LoisGNS), many thanks!

## Batch Downloading/Updating of Fanfiction.net 
Using  
- Windows (I'm using Windows 7)
- Calibre
- [FanfictionDownloader] (FFD)  0.9.4 (https://www.fanfictiondownloader.net/)
- FanFicFare (FFF) Calibre Plugin 4.5.0

### Setup

If you are only downloading or updating one or two stories, one of the more manual options may be less trouble, but if you have several to update or download, this will save you from clicking through multiple screens and/or running them one at a time through WebToEpub. 

Before proceeding, you need to edit Personal.Ini in FFF to use FFD's cache. You only need to do this once. However, if you want to use FFD's cache sometimes and your browser's cache other times, you'll need to re-edit the personal.ini settings each time you change cache source, so always comment out (start the line with a hash symbol (#)) the setting you're not using so you can restore it easily.

**To edit personal.ini:**

1. Select Configure FanFicFare:

[[images/FanFictionDownloader-FanFicFare-Batch/image0001.png]]

2. Go to the second tab, "personal.ini" 

[[images/FanFictionDownloader-FanFicFare-Batch/image0002.png]]

3. Click Edit personal.ini.

4. Find your browser cache line:

[[images/FanFictionDownloader-FanFicFare-Batch/image0003.png]]

If you've already configured [Browser Cache Feature], you'll see a block of text like this:

```
## windows:
### Chrome:
#browser_cache_path:C:\Users\YourUser\AppData\Local\Google\Chrome\User Data\Default\Cache
#browser_cache_path:C:\Users\YourUser\AppData\Local\Google\Chrome\User Data\Profile 1\Cache
### Firefox
#browser_cache_path:C:\Users\YourUser\AppData\Local\Mozilla\Firefox\Profiles\xxxxxxx.default\cache2
```

Note that each line that starts with "#" is commented out and so will not be executed. Comment out (don't delete) any references to your Chrome or Firefox cache (so you can easily restore them later, if desired) and insert the following (replacing "yourusername" with your actual username):
`browser_cache_path:C:\Users\YourUserName\AppData\Local\fanficdownloader\cache\QtWebEngine\Default\Cache`

Also, if you weren't using the browser cache feature previously, make sure the entry under www.fanfiction.net is set as follows (the lines starting with "##" aren't essential - they're comments.

```
[www.fanfiction.net]

## browser cache will only be used if use_browser_cache:true and ONLY
## for a few sites.  Requires a browser_cache_path set in
## [defaults].
use_browser_cache:true
```

### Each time you want to download  a batch of stories

1. In FFF, select Download from URL

[[images/FanFictionDownloader-FanFicFare-Batch/image0004.png]]

2. Populate the FFF Download from URL window using _one_ of the following methods:

    a. Open Fanfiction.net and navigate to a page containing stories you would like to download or update. Highlight the Drag and drop from there into the FFF URL window:

[[images/FanFictionDownloader-FanFicFare-Batch/image0005.png]]

    b. Copy & paste one or more URLs you received via email notification into the window.

    c. Get an entire web page's worth of links.

First select Get Story URLs from Web Page

[[images/FanFictionDownloader-FanFicFare-Batch/image0006.png]]

This will pop up, and you should type or paste the relevant URL into the box, then click "For Individual Books," since I don't think anthologies are used in Fanfic.net. 

[[images/FanFictionDownloader-FanFicFare-Batch/image0007.png]]

___

Any of these methods (2a through 2c above) will result in a populated FFF window that will look something like this:
[[images/FanFictionDownloader-FanFicFare-Batch/image0008.png]]

Select whichever download options you prefer. Leave the window open and don't click "OK" yet.

3. Create a plain text file.

Open any text editor, such as Notepad, copy/paste the contents of the FFF Download from URL window into the editor and save it as a plain text file (*.txt) in a convenient location. I use the same folder to which I direct FFD downloads.

**DO NOT CLOSE** the FFF Download From URL Window; you'll be using it later in the process. (However, if you accidentally close it, you can paste the entries back in from the text file you just saved).
[[images/FanFictionDownloader-FanFicFare-Batch/image0009.png]]

4. Use FFD to download the stories.

    a. First, open FFD if it isn't already open 

    b. Check and update your configuration, if necessary;

[[images/FanFictionDownloader-FanFicFare-Batch/image0010.png]]

Make sure you know where your downloads will go, and update (click the button with three dots) if you wish:

[[images/FanFictionDownloader-FanFicFare-Batch/image0011.png]]

The remaining options can be set however you like.

    c. Now use the menu to select Read links from file:

[[images/FanFictionDownloader-FanFicFare-Batch/image0012.png]]

This will pop up:

[[images/FanFictionDownloader-FanFicFare-Batch/image0013.png]]

Click OpenFile to select the file you have just created or updated. You will get a standard Explorer-type screen to navigate to the file. Select the file name, then click Open at the bottom of the window that will appear.

FFD will now download the stories. It will download, not update, so you will end up with the entire story to date, even if your intention is only to update one or two chapters. That's ok, since you're just using FFD to populate its cache for FFF to use; you can delete FFD's version of the stories when done.

FFD will show you a progress window:

[[images/FanFictionDownloader-FanFicFare-Batch/image0014.png]]

When the process completes, you should have files corresponding to each story in the folder you designated.

5. Let FFF do the rest.

Go back to the FFF Download from URL window (remember, you left it open!) and click OK (if you inadvertently closed it, as I did while doing screen-grabs, just go back to your text tile and copy/paste the text back into the window.) 

If all has gone well, FFF should go through its usual routine and in due course you will have your updates.

6. Delete the redundant files that FFD saved.

This step is optional, but if the above worked as expected, the FFD-saved files aren't needed and will only clutter up your hard drive. 
___
Thanks, [LoisGNS](https://github.com/LoisGNS) for providing this guide.

[LoisGNS]: https://github.com/LoisGNS
[FanfictionDownloader]: https://www.fanfictiondownloader.net/
[Browser Cache Feature]: BrowserCacheFeature
