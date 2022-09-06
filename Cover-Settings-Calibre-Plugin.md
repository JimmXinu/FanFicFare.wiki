# Work In Progress
This document is not complete and does not apply prior to FanFicFare v4.16.

# Calibre Cover Settings in the FanFicFare Plugin
Starting in FanFicFare v4.16, the settings used to control Calibre Covers for downloaded books are somewhat changed.  [Issue 878](878) details why the **Update EPUB Cover?** checkbox was removed.

As with so many things in FanFicFare, some parts are controlled in the Plugin's GUI Config dialog while other parts are controlled by settings in `personal.ini`.  This document will try to explain how to use both, staring with some common use cases and then covering [the Gritty Details](#the-gritty-details).

The short version is that the FanFicFare basically has two parts, the **Downloader** and the **Plugin**.  

The **Downloader** gets a cover image for a story from the site (generally) and writes it into the EPUB.  The **Downloader** is controlled by `personal.ini` settings.

The **Plugin** can take the cover image from the EPUB and set Calibre's Cover with, and/or generate new covers.  The **Plugin** is controlled by the GUI FanFicFare > Configuration > Calibre Cover.

### FanFicFare > Config > Calibre Cover

This is what the Calibre Cover tab of FanFicFare plugin's Configuration looks like (circa v4.16):

[[images/Cover-Settings-Calibre-Plugin/00 Cover Defaults.png]]

Summarized in a smaller form that I will use for later examples:
#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, if EPUB has a cover image**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **Yes, unless FanFicFare found a cover image**
  - _Generate Covers Only for New Books_: **On**
  - _Inject/update the generated cover inside EPUB_: **Off**
  - Which GC radio button: **Calibre Generate Cover** 
  - Generate Cover(Plugin) Settings:
     - _Default_: **Blank**
     - _Sites_: **Blank**
  - _Allow generate_cover_settings from personal.ini to override_: **On**

Some settings may be left out of specific examples if they aren't needed or don't matter.

-----
## Default Settings for New Users
This is what new users will have when they first install FanFicFare plugin.

Existing users may have different settings--the defaults were different before FanFicFare v4.16.
 
#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, if EPUB has a cover image**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **Yes, unless FanFicFare found a cover image**
  - _Generate Covers Only for New Books_: **On**
  - _Inject/update the generated cover inside EPUB_: **Off**
  - Which GC radio button: **Calibre Generate Cover** 

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
1. Generate a cover if there isn't a cover image in the story.
   - But only when new, because Calibre's Generate Cover is random every time.
1. Use Calibre's builtin Generate Cover by default because the Generate Cover plugin is optional.

A typical example of a Calibre generated cover (shrunk to 25% for page placement purposes):

[[images/Cover-Settings-Calibre-Plugin/calibre-generated-cover.jpeg]]

#### Some basic changes you could make from this setup are:
- Set _Set Calibre Cover Only for New Books_: **On** to only get the cover from the story the first time you download a it.
  - Useful if you like making custom covers and don't want them changed.
  - However, you will miss out if the author changes the story cover.
- Set _Generate Covers Only for New Books_: **Off** to get a random generated cover on every update.  
  - Calibre's Generate Cover is configurable, but that's outside the scope of this document.
- Set _Inject/update the generated cover inside EPUB_: **On**, the randomly generated cover will also be put inside the EPUB.  
  - Typically, I do not recommend this--it complicates matters with more involved setups.  But some users like it.
  - Once injected in the EPUB, the cover will count as 'found in the EPUB' during future updates.
     - So if you inject a generated cover, then manually set or generate a different cover without also manually updating it in the EPUB, it will revert to the previously generated and inject cover on story update.

Now two more different options for when the story doesn't have a cover image:

-----
## Settings to Render Title Page when No Cover Image
(This is a simplified version of the setup JimmXinu uses.)

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, Always**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **No**

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
1. When there's no cover image in the EPUB, render Title Page (the first page of the epub) as an image and use it as the cover.
   - Depending on several factors, the Title Page may render too small to be useful.  You can increase it with CSS in `personal.ini`, adjust the numbers to taste:
```
[epub]
add_to_output_css:
 body.fff_titlepage {font-size: 3vmax; margin: 1vmax;}
```
A typical example (shrunk to 25% for page placement purposes):

[[images/Cover-Settings-Calibre-Plugin/rendered-titlepage.jpeg]]

#### Some basic changes you could make from this setup are:
- Set _Set Calibre Cover Only for New Books_: **On** to only get the cover from the story the first time you download a it.
  - Useful if you like making custom covers and don't want them changed.
  - However, you will miss out if the author changes the story cover, keeping rendered title pages forever.

-----
## Settings for a Default Image when No Cover Image
You will need to have at least one default cover image saved to use.  However, you can also easily use different images for different sites.

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, Always**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **No**
- In `personal.ini` add a `default_cover_image` setting or settings:
```
[defaults]
## used when there isn't a site (or story) specific setting
default_cover_image:file:///C:/Users/YourUser/Documents/fff covers/default.jpeg
## ...
## optionally, set for specific sites:
[archiveofourown.org]
default_cover_image:file:///C:/Users/YourUser/Documents/fff covers/ao3.jpeg
```

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
1. When there's no cover image in the the story, FFF will instead put the configured `default_cover_image` in the EPUB.
   - The `default_cover_image` is copied into the EPUB _during download_--that's why it's a `personal.ini` setting.
   - If a cover image is later added to the story by the author, it will replace the default on update.

#### Some basic changes you could make from this setup are:
- Set _Set Calibre Cover Only for New Books_: **On** to only get the cover from the story the first time you download a it.
  - Useful if you like making custom covers and don't want them changed.
  - However, you will miss out if the author changes the story cover, keeping the default image forever.

-----
## Settings to Use Generate Cover Plugin when No Cover Image
The [Generate Cover] plugin (sometimes just GC) is highly configurable and lets you control many aspects of the resulting cover.  For example, you can include the values of various Calibre columns in the generated cover.

For this example, we assume you are using GC basic settings without an image or with a static image, but not {Current Cover}.

To use this configuration, you will need to:
1. Install the [Generate Cover] plugin
1. Create or customize a GC setting, either without an image or with a static image, but not {Current Cover}.
1. Note the name of your GC setting.

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, if EPUB has a cover image**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **Yes, unless FanFicFare found a cover image**
  - _Generate Covers Only for New Books_: **Off**
  - _Inject/update the generated cover inside EPUB_: **Off**
  - Which GC radio button: **Plugin Generate Cover** 
  - Generate Cover(Plugin) Settings:
     - _Default_: **(Your GC setting name)**
     - You can also create and select GC settings for specific fanfiction sites.

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
1. Generate a cover if there isn't a cover image in the story.
   - If you configured a GC setting for a particular site, it will be used.
   - Otherwise the one you set for Default will be used.
   - No cover will be generated if there isn't a site or Default GC setting selected.
   - GC will run every update, because GC covers are much more likely to include changes, like if you put chapters, word count, etc, in the GC setting.

#### Some basic changes you could make from this setup are:
- Set _Set Calibre Cover Only for New Books_: **On** to only get the cover from the story the first time you download a it.
  - Useful if you like making custom covers and don't want them changed.
  - However, you will miss out if the author changes the story cover.
- Set _Generate Covers Only for New Books_: **On** only generate the cover once.
  - A minor performance improvement if you don't include anything that changes in your GC setting.
  - Generated cover will still be replaced if the story has a cover added by the author.
- Set _Inject/update the generated cover inside EPUB_: **On**, the GC generated cover will also be put inside the EPUB.  
  - Typically, I do not recommend this--it complicates matters with more involved setups.  But some users like it.

-----
## Settings to use Generate Cover Plugin WITH Story Cover Image
The [Generate Cover] plugin (sometimes just GC) is highly configurable and lets you control many aspects of the resulting cover.  For example, you can include the values of various Calibre columns in the generated cover.

For this example, we assume you are using GC settings that **do** use {Current Cover}.

This example depends on having `default_cover_image` settings so that _all_ EPUBs downloaded have a cover image.

To use this configuration, you will need to:
1. Install the [Generate Cover] plugin
1. Create or customize at least one GC setting, using {Current Cover} for the image.
1. Note the name of your GC setting(s).

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, Always**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **Yes, Always**
  - _Generate Covers Only for New Books_: **Off**
  - _Inject/update the generated cover inside EPUB_: **Off**
  - Which GC radio button: **Plugin Generate Cover** 
  - Generate Cover(Plugin) Settings:
     - _Default_: **(Your GC setting name)**
     - You can also create and select GC settings for specific fanfiction sites.

- In `personal.ini` add a `default_cover_image` setting or settings:
```
[defaults]
default_cover_image:file:///C:/Users/YourUser/Documents/fff covers/default.jpeg
## ...
[archiveofourown.org]
default_cover_image:file:///C:/Users/YourUser/Documents/fff covers/ao3.jpeg
```

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
   - The `default_cover_image` will be used if there isn't a cover provided by the author.
1. Generate a cover using the cover image from the EPUB.
   - Because you configured the GC setting to use {Current Cover}, and FFF puts the EPUB cover into Calibre cover just before GC runs, for that brief moment, it is the {Current Cover}.
   - If you configured a GC setting for a particular site, it will be used.
   - Otherwise the one you set for Default will be used.
   - No cover will be generated if there isn't a site or Default GC setting selected.
   - GC will run every update, because GC covers are much more likely to include changes, like if you put chapters, word count, etc, in the GC setting.

#### Some basic changes you could make from this setup are:
- Do NOT _Set Calibre Cover Only for New Books_: **On** by itself.
  - Because you are generating a cover every update, if the EPUB cover is not brought into Calibre each time before running GC, the previously generated cover will be used, leading to a cover within cover, one recursion deeper every update.
- Set _Generate Covers Only for New Books_: **On** to only generate the cover once.
  - Also need to set _Set Calibre Cover Only for New Books_: **On**, otherwise the GC cover will be replaced on update.
  - A minor performance improvement if you don't include anything that changes in your GC setting.

- Set _Inject/update the generated cover inside EPUB_: **On**, the GC generated cover will also be put inside the EPUB.  
  - Typically, I do not recommend this--it complicates matters with more involved setups.  But some users like it.  

-----
## Settings to use Generate Cover Plugin WITH Story Cover Image and WITHOUT
The [Generate Cover] plugin (sometimes just GC) is highly configurable and lets you control many aspects of the resulting cover.  For example, you can include the values of various Calibre columns in the generated cover.

For this example, we assume you have at least _two_ GC settings, one that **does** use {Current Cover} and one that **does not**.

To use this configuration, you will need to:
1. Install the [Generate Cover] plugin
1. Create or customize one GC setting that **does** use {Current Cover} for the image.
1. Create or customize *another* GC setting that **does not** use {Current Cover}, instead using a static image or no image.
1. Note the names of your both your GC setting(s).  For this example, they are assumed to be `Uses Current Cover` and `No Image Found`.

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, if EPUB has a cover image**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **Yes, Always**
  - _Generate Covers Only for New Books_: **Off**
  - _Inject/update the generated cover inside EPUB_: **Off**
  - Which GC radio button: **Plugin Generate Cover** 
  - Generate Cover(Plugin) Settings:
     - _Default_: _Leave Blank_
     - Also leave sites blank.
     - An alternative that does use the GUI settings will be discussed below.
  - _Allow generate_cover_settings from personal.ini to override_: **On**
     - At the bottom of the dialog, under the list of sites.
     - On by default, only matters if you do have `generate_cover_settings` in `personal.ini`.

- In `personal.ini` add a `generate_cover_settings` setting:
```
[defaults]
generate_cover_settings:
# Cover found during download
 ${cover_image}=>(specific|first|force|default)=>Uses Current Cover
# No cover found during download
 ${cover_image}=>^(|old)$=>No Image Found
```
- Remove (or comment out) `default_cover_image` settings with this configuration.
   - At least while first setting it up.  Further discussion below.

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
1. GC is run on updates, using `generate_cover_settings` to select which GC setting.
   - GC will run every update, because GC covers are much more likely to include changes, like if you put chapters, word count, etc, in the GC setting.
   1. GC Setting `No Image Found` is used when no cover image was found during download or update.  (See [Where do Covers Come from?](#where-do-covers-come-from) for the differences between 'old', 'specific', 'first', etc.)
   1. GC Setting `Uses Current Cover` is used when a cover image was found during download or update.
      - Because you configured the GC setting to use {Current Cover}, and FFF puts the EPUB cover into Calibre cover just before GC runs, for that brief moment, it is the {Current Cover}.

#### Some basic changes you could make from this setup are:
- Do NOT _Set Calibre Cover Only for New Books_: **On** by itself.
   - Because you are generating a cover every update, if the EPUB cover is not brought into Calibre each time before running GC, the previously generated cover will be used, leading to a cover within cover, one recursion deeper every update.
- Set _Generate Covers Only for New Books_: **On** to only generate the cover once.
   - Also need to set _Set Calibre Cover Only for New Books_: **On**, otherwise the GC cover will be replaced on update.
   - A minor performance improvement if you don't include anything that changes in your GC setting.
- Set _Inject/update the generated cover inside EPUB_: **On**, the GC generated cover will also be put inside the EPUB.  
   - Typically, I do not recommend this--it complicates matters with more involved setups.  But some users like it.  
   - The possibility of users injected the generated cover is why the example gives `cover_image`==`old` the same processing as no image found.
- Set `default_cover_image` in `personal.ini`: 
   - For certain sites, eg under `[archiveofourown.org]`,
   - Or even specific stories, eg under `[https://archiveofourown.org/works/30186864/chapters/74377722]`.
   - GC will use `Uses Current Cover` with the `default_cover_image` instead of `No Image Found` when the story has no cover of it's own.
   - Useful if instead of a static image, your 'no cover found' GC setting doesn't have an image at all, but you want some stories or sites still have an image.
- Remove (or comment out) `${cover_image}=>^(|old)$=>No Image Found` and instead use the FFF Config GUI to choose Default and Site GC settings.
   - Helpful if you want to have different GC settings per site and to not have to remember the exact GC settings names to type in `personal.ini`. 




# Locking in 'Custom' covers with inject and `old` goes here






# The Gritty Details
## Where do Covers Come from?
Where does FanFicFare get cover images from and how are they chosen?  There are currently five different sources cover images can come from:
- `specific` - Many stories have a specifically designated cover image.  
   - Not all sites support cover images.
   - Not all stories have cover images even when the site supports it.
- `first` - On many sites and in many stories, it is the convention to put a cover image in the story description (aka summary) or early in the story text.  
    - When there is no specific cover image, the first image found in the story will be used.
- `default` - When there is no `specific` or `first` cover image, a default will be used: 
    - `default_cover_image` in `personal.ini`, if it has been set.
- `old` - When updating an existing EPUB that already had a cover image, and:
    - No `specific`, `first` or `default` image was found, the pre-existing cover image will be used;  
    - Unless `use_old_cover:true` in `personal.ini`, then `old` will take precedence over `specific`, `first` and `default`.
- `force` - If `force_cover_image` in `personal.ini` has been set for a story; 
    - The image URL referenced by `force_cover_image` will be used, 
    - Regardless of all other cover types above.

But of course, it's still not that easy, now we come to:

### `personal.ini` Settings that Affect Covers
There are several `personal.ini` settings that affect where FFF gets cover images from.  Some were mentioned above.  Some weren't but can still affect things.

- `include_images` - Default: `true` - Controls whether FanFicFare includes any images at all in a download, including cover images.  
    - The one exception is a pre-existing EPUB cover, aka `old` cover image during EPUB update.  
    - **Note**: Updating with `include_images:false` will not just prevent image download, it will *remove* images except `old` cover from an EPUB.  Do not experiment with any EPUB you care about.
- `make_firstimage_cover` - Default: `true` - Prevents a `first` type cover.  
    - Useful for sites/stories that have images without routinely having a suitable cover as the first image.
- `cover_exclusion_regexp` - Default: Varies by site - A Regular Expression to match and exclude image URLs as covers.  
    - Some sites have common emojis, awards, or their own default cover image that should never be used as covers.
    - Only applies to `specific` and `first` cover types.
- `default_cover_image` - Default: None - A URL or file path to an image file to use when no `specific` or `first` cover is found
- `use_old_cover` - Default: `false` - Makes `old` cover, aka a pre-existing EPUB cover, take precedence over `specific`, `first` and `default`.  
   - New in FanFicFare v4.16.
- `force_cover_image` - Default: None - An image URL to use for cover ignoring all other cover types.  
   - New in FanFicFare v4.16.

- `keep_summary_html` - Default: `true` - FanFicFare used to routinely strip the HTML from description aka summary.  
    - If set `false`, images in the description aka summary will not be found by `make_firstimage_cover`.
- `never_make_cover` - Default: `false` - Prevents `specific` and `first` cover types, but not `default`, `old` or `force` types.
    - Use `use_old_cover` or `force_cover_image` instead starting in FanFicFare v4.16.


[878]:https://github.com/JimmXinu/FanFicFare/issues/878
[Generate Cover]:https://www.mobileread.com/forums/showthread.php?t=124219
