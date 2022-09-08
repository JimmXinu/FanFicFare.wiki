# Work In Progress
This document is not complete and does not apply prior to FanFicFare v4.16.

# Calibre Cover Settings in the FanFicFare Plugin
Starting in FanFicFare v4.16, the settings used to control Calibre Covers for downloaded books are somewhat changed.  [Issue 878](878) details why the **Update EPUB Cover?** checkbox was removed.

As with so many things in FanFicFare, some parts are controlled in the Plugin's GUI Config dialog while other parts are controlled by settings in `personal.ini`.  This document will try to explain how to use both, with some common use cases, then covering [the Gritty Details](#the-gritty-details) and finally the more [Advanced and Esoteric Use Cases](#advanced-details-and-use-cases).

#### The Short Version
FanFicFare basically has two parts, the **Downloader** and the **Plugin**.  

The **Downloader** does all of the communication with fanfiction sites and downloading of stories.  
The **Downloader** gets a cover image for a story from the site (generally) and writes it into the EPUB.  
The **Downloader** is controlled by `personal.ini` settings.  

The **Plugin** provides all of the integration between the **Downloader** and Calibre.  
The **Plugin** can take the cover image from the EPUB to set Calibre's Cover and/or generate new covers.  
The **Plugin** is controlled by the GUI FanFicFare > Configuration > Calibre Cover.  [Mostly](#personalini-settings-that-affect-plugin-generated-covers).

##### EPUB Cover vs Calibre Cover
During story download, the FanFicFare **Downloader** can include a cover image in the EPUB (aka EPUB cover, aka cover image, aka story cover), depending on whether the story has a cover and `personal.ini` settings.

After story download, the FanFicFare **Plugin** can set or update the cover in the Calibre library (aka Calibre Cover) from the EPUB, or by generating a cover.

##### Calibre Cover vs E-Reader Device Cover
For most e-Reader devices (plus the Calibre Content server, Calibre Conversion, and even Calibre's Edit book feature), Calibre will automatically set the Calibre Cover from the library to be the cover on the device (or shown on the content server, embedded in the new format, etc).

Most of the time, the Calibre Cover will be the one you see.

The one major exception, oddly, seems to be Calibre's own book viewer.  That will still show you the EPUB cover.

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

## Default Settings for New Users
This is what new users will have when they first install FanFicFare plugin.

<details>
  <summary>Expand</summary>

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

A typical example of a Calibre generated cover (shrunk for page placement purposes):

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
</details>

## Settings to Render Title Page when No Cover Image
(This is a simplified version of the setup JimmXinu uses.)
<details>
  <summary>Expand</summary>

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
A typical example (shrunk for page placement purposes):

[[images/Cover-Settings-Calibre-Plugin/rendered-titlepage.jpeg]]

#### Some basic changes you could make from this setup are:
- Set _Set Calibre Cover Only for New Books_: **On** to only get the cover from the story the first time you download a it.
  - Useful if you like making custom covers and don't want them changed.
  - However, you will miss out if the author changes the story cover, keeping rendered title pages forever.
</details>

## Settings for a Default Image when No Cover Image
You will need to have at least one default cover image saved to use.  However, you can also easily use different images for different sites.
<details>
  <summary>Expand</summary>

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

</details>

## Settings to Use Generate Cover Plugin when No Cover Image
The [Generate Cover] plugin (sometimes just GC) is highly configurable and lets you control many aspects of the resulting cover.  For example, you can include the values of various Calibre columns in the generated cover.
<details>
  <summary>Expand</summary>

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

A typical example of a GC generated cover using the default settings (shrunk for page placement purposes):

[[images/Cover-Settings-Calibre-Plugin/plugin-generated-cover.jpeg]]

#### Some basic changes you could make from this setup are:
- Set _Set Calibre Cover Only for New Books_: **On** to only get the cover from the story the first time you download a it.
  - Useful if you like making custom covers and don't want them changed.
  - However, you will miss out if the author changes the story cover.
- Set _Generate Covers Only for New Books_: **On** only generate the cover once.
  - A minor performance improvement if you don't include anything that changes in your GC setting.
  - Generated cover will still be replaced if the story has a cover added by the author.
- Set _Inject/update the generated cover inside EPUB_: **On**, the GC generated cover will also be put inside the EPUB.  
  - Typically, I do not recommend this--it complicates matters with more involved setups.  But some users like it.

</details>

## Settings to use Generate Cover Plugin WITH Story Cover Image
The [Generate Cover] plugin (sometimes just GC) is highly configurable and lets you control many aspects of the resulting cover.  For example, you can include the values of various Calibre columns in the generated cover.

<details>
  <summary>Expand</summary>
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

</details>

## Settings to use Generate Cover Plugin WITH Story Cover Image and WITHOUT
The [Generate Cover] plugin (sometimes just GC) is highly configurable and lets you control many aspects of the resulting cover.  For example, you can include the values of various Calibre columns in the generated cover.
<details>
  <summary>Expand</summary>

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

</details>

-----
# The Gritty Details
As mentioned in [the Short Version](#the-short-version), FanFicFare really has two parts, the **Downloader** which does all the downloading and EPUB formatting, and the **Plugin** which provides the integration between the **Downloader** and Calibre.

The **Downloader** is responsible for getting cover images from sites and is controlled from `personal.ini` settings.

How `personal.ini` works and how different site/story/etc sections interact is documented in the [INI-File wiki page](../INI-File).

## Where do EPUB Covers Come from?
Where does FanFicFare **Downloader** get cover images from and how are they chosen?  There are currently five different sources cover images can come from:
- `specific` - Many stories have a specifically designated cover image.  
   - Not all sites support cover images.
   - Not all stories have cover images even when the site supports it.
- `first` - On many sites and in many stories, it is the convention to put a cover image in the story description (aka summary) or early in the story text.  
    - When there is no specific cover image, the first image found in the story will be used.
    - While on by default, `first` covers can be disabled by setting `make_firstimage_cover:false` in `personal.ini`.
    - This will--not infrequently--pick up the first random image in the story and call it the cover.
- `default` - When there is no `specific` or `first` cover image, a default can be used: 
    - `default_cover_image` in `personal.ini`, if it has been set.
- `old` - When updating an existing EPUB that already had a cover image, and:
    - No `specific`, `first` or `default` image was found, the pre-existing cover image will be used;  
    - Unless `use_old_cover:true` in `personal.ini`, then `old` will take precedence over `specific`, `first` and `default`.
- `force` - If `force_cover_image` in `personal.ini` has been set for a story; 
    - The image URL referenced by `force_cover_image` will be used, 
    - Regardless of all other cover types above.

`specific`, `first`, `default`, `old` & `force` (plus the empty value for when FanFicFare **Downloader** finds no cover) are not just convenient labels, but also values set into the FanFicFare metadata entry `cover_image`.  This is most useful with the `generate_cover_settings` setting mention in examples above and in [more detail below](#personalini-settings-that-affect-plugin-generated-covers).

### `personal.ini` Settings that Affect **Downloader** Covers
There are several `personal.ini` settings that affect where the FanFicFare **Downloader** gets cover images from.  Some were mentioned above.  Some weren't, but can still affect things.

#### Common Cover Settings
These are the more commonly used cover affecting `personal.ini` settings:
- `default_cover_image` - Default: None - A URL or file path to an image to use for cover when no `specific` or `first` cover is found.
- `force_cover_image` - Default: None - A URL or file path to an image to use for cover _ignoring all other cover types_.
   - New in FanFicFare v4.16.
   - Useful if you use a cover scheme that uses the EPUB cover, but you don't like the cover for a particular story.
   - Similar to `default_cover_image`, but highest precedence instead of least.
   - A more logical replacement for using `never_make_cover:true` and `default_cover_image` on particular stories.
   - Note that if the `force_cover_image` download fails, normal `specific`, `first`, `default` will be used, as if `force_cover_image` was not set.
- `use_old_cover` - Default: `false` - Makes `old` cover, aka a pre-existing EPUB cover, take precedence over `specific`, `first` and `default`, but not `force`.
   - New in FanFicFare v4.16.
   - Useful if you like to inject/update cover images into your EPUB and don't want FanFicFare to overwrite them.
   - A partial replacement for the deprecated **Update EPUB Cover?** checkbox.
- `make_firstimage_cover` - Default: `true` - Whether or not to make a `first` type cover.  
    - Most useful to set `false` for sites or stories that have images without having a suitable cover as the first image.

#### Uncommon Cover Settings
These also affect covers, but are less likely for most users to touch:
- `include_images` - Default: `true` - Controls whether FanFicFare downloads images at all, including cover images.  
    - The one exception is a pre-existing EPUB cover, aka `old` cover image during EPUB update.  
    - **Note**: Updating with `include_images:false` will not just prevent image download, it will _permanently remove_ all images except `old` cover from an EPUB.  The only way to recover will be to download the entire story again (Overwrite mode).  Do not experiment with any EPUB you care about.
- `cover_exclusion_regexp` - Default: Varies by site - A Regular Expression to match and exclude image URLs as covers.  
    - Some sites have common emojis, awards, or their own default cover image that should never be used as covers.
    - Only applies to `specific` and `first` cover types.
- `keep_summary_html` - Default: `true` - FanFicFare used to routinely strip the HTML from description aka summary.  
    - If set `false`, images in the description aka summary will not be found by `make_firstimage_cover`.
- `never_make_cover` - Default: `false` - Prevents `specific` and `first` cover types, but not `default`, `old` or `force` types.
    - Better to use `use_old_cover` or `force_cover_image` instead starting in FanFicFare v4.16.
    - Not quite deprecated, but almost.  
- `cover_min_size` - Default: `10,10` - `specfic` and `first` cover images will only be used if both x & y dimensions exceed those set in `cover_min_size`.

### `personal.ini` Settings that Affect **Plugin** Generated Covers
There are a few violations to the general rule that **Downloader** options are in `personal.ini` and **Plugin** options are in the plugin's Configuration GUI.  

For this discussion, the important one is `generate_cover_settings`, already show in [one example](#settings-to-use-generate-cover-plugin-with-story-cover-image-and-without) above.

`generate_cover_settings` is a very generalized feature that lets you choose between Generate Cover plugin settings based on almost anything in the story metadata.

For our examples, the most important is `cover_image` indicating where the **Downloader** got the EPUB cover from.

Copied from plugin's `defaults.ini`:
```
## If you have the Generate Cover plugin installed, you can use the
## generate_cover_settings parameter to intelligently decide which GC
## setting to run.  There are three parts 1) a template of which
## metadata part(s) to look at, 2) a regular expression to match the
## template, and 3) the name of the GC setting to use, which must
## match exactly.  Use this parameter in [defaults], or by site eg,
## [ficwad.com]
## Make sure to keep at least one space at the start of each line and
## to escape % to %%, if used.
## template => regexp to match => GC Setting to use.
## To use this, make sure you go to the Generate Cover tab in FanFicFare
## config and check 'Allow generate_cover_settings from personal.ini
## to override'
## You can check for an existing cover image in the metadata
## cover_image.  cover_image can be:
## specific -- The site has an image that is specifically this story's cover
## first -- The first image in the story or story desc is used as cover
## default -- A default_cover_image was used
## old -- There was already a cover image in the epub.
## This is useful because GC plugin can use the existing image.
#generate_cover_settings:
# ${category} => Buffy:? [tT]he Vampire Slayer => BuffyCover
# ${category} => Star Trek => StarTrekCover
# ${cover_image} => ^$ => CompleteCover
# ${cover_image} => (specific|first|default) => CoverWithOrigImage
```

-----
# Advanced Details and Use Cases

## I want to make all custom covers in my Calibre Library
...but I don't care about what's in the EPUB.

<details>
  <summary>Expand</summary>

Recommended settings are:

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, if EPUB has a cover image**
  - _Set Calibre Cover Only for New Books_: **On**
- _Generate Calibre Cover_: **No**

With these settings, FanFicFare will give you a cover image only for new stories.  You may make any changes to Calibre Covers in your library and FanFicFare will not overwrite them.

The EPUB cover, however, will still be the story cover from the site and will be updated on story update if it changes.  I tend to view that as a feature, because then you still have the original story cover image easily available.  In Calibre Edit metadata, select the EPUB format and click the 'Cover' button to get the EPUB cover back in Calibre.
</details>

## I want my Custom Covers inside my EPUBs
If you have reviewed [EPUB Cover vs Calibre Cover](#epub-cover-vs-calibre-cover) and [Calibre Cover vs E-Reader Device Cover](https://github.com/JimmXinu/FanFicFare/wiki/Cover-Settings-Calibre-Plugin/_edit#calibre-cover-vs-e-reader-device-cover) and decided you want to put your own custom covers inside your FanFicFare download EPUBs, it's possible, but slightly more complicated.

(Putting automatically _Generated Covers_ inside your EPUBs with _Inject/update the generated cover inside EPUB_: **On** is described in the various cases above.)
<details>
  <summary>Expand</summary>

First, recommended settings are:

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, if EPUB has a cover image**
  - _Set Calibre Cover Only for New Books_: **On**
- _Generate Calibre Cover_: **No**

With these settings, FanFicFare will give you a cover image only for new stories.  You may make any changes to Calibre Covers in your library and FanFicFare will not overwrite them.

Second, set `use_old_cover:true` in `personal.ini`:
```
[defaults]
use_old_cover:true
```

When you create or set a custom Calibre Cover for a book, you **also** need to [inject or update the cover into the EPUB](#injecting--updating-epub-covers).  FanFicFare doesn't help you with this step.

Now any time you update a story with FanFicFare, whatever cover is already in the EPUB, ie the cover you make and injected, will be retained.  

### Injecting / Updating EPUB Covers
There are two commonly used tools in Calibre for injecting/updating covers inside EPUBs.

#### Polish books (Builtin Calibre Feature)
The builtin Calibre feature _Polish books_ can perform a number of tasks, the _Update the cover in the book files_ option is near the middle of the list.  Running this will inject or update the cover inside the EPUB will the current Calibre Cover image.  

Note that Polish always names the cover HTML file `titlepage.xhtml`--FFF uses `cover.xhmtl` and `title_page.xhtml` for the Title Page.  Only really matters if you also Edit your EPUBs.

#### Modify ePUB (Calibre Plugin)
As an optional plugin, you need to install [Modify ePUB] before you can use it.

The Modify ePUB plugin can also perform a number of tasks, the _Insert or replace cover_ option is in the right column, in the _Cover_ section.  Running this will inject or update the cover inside the EPUB will the current Calibre Cover image.  

Like Polish, Modify ePUB also names the cover HTML file `titlepage.xhtml`--FFF uses `cover.xhmtl` and `title_page.xhtml` for the Title Page.  Only really matters if you also Edit your EPUBs.

### Removing Existing EPUB Covers
The Polish book feature doesn't have an option to remove covers.  Modify ePUB can be used from the Library on multiple books, or Edit book on a single book at a time.

#### Modify ePUB (Calibre Plugin)
As an optional plugin, you need to install [Modify ePUB] before you can use it.

The Modify ePUB plugin can also perform a number of tasks, the Remove existing cover_ option is in the right column, in the _Cover_ section.  Running this will remove the cover inside the EPUB, if there is one.

### ORIGINAL_EPUB Caveat: 
Both **Polish books** and **Modify ePub**, like several other Calibre features, will leave a backup format of the EPUB called ORIGINAL_EPUB.  The problem is that if you call Polish again--**or Convert**--Calibre will use ORIGINAL_EPUB instead of EPUB as the source.  If you then Convert to another format, it doesn't matter because Convert also uses the Calibre Cover.  But if you Polish a cover in, then Edit the EPUB, _then_ Convert, your edits will not appear in the target format because it used ORIGINAL_EPUB as the source.
</details>

## I want a Different Cover Image for Only A Certain Story
...but I want automatic covers most of the time.

The `force_cover_image` is specifically for this case.  For example, if a story has multiple images in it, and you prefer the second or third as the cover instead of the first.  Or you like a reader contributed cover image better than the one the author used.
<details>
  <summary>Expand</summary>

1. Note the story URL.
1. Note the URL of the image you want to be the cover.  Many browsers have a right-click 'Copy image link' option.
1. Edit `personal.ini`, add (or edit) a section for that story with `force_cover_image`.
```
Here's a concrete example:
[https://forums.sufficientvelocity.com/threads/archer-worm-x-fate.51898]
force_cover_image:https://imgur.com/zu3CR4D.png
```

In past, some users combined  `never_make_cover:true` and `default_cover_image` to get basically the same effect.  This is a cleaner way to do it.
</details>

## What about FanFicFare Anthology Books?
Cover handling gets a bit more complicated again when dealing with the FanFicFare **Plugin** Anthology feature.  

For a start, the FanFicFare **Download** doesn't know anything about Anthologies.  So all of the [`personal.ini` Settings that Affect Downloader Covers](#personalini-settings-that-affect-downloader-covers) apply to the individual stories in the Anthology, not the Anthology book itself.

But the **Plugin** settings apply to the Anthology book and *not* the individual stories inside.  Including `generate_cover_settings`--and there's a FanFicFare metadata entry especially for this: `anthology`==`true` only for Anthology books.

By default, the cover of the first story in the Anthology will be the Anthology cover.  You can use the `force_cover_image` setting as [described above](#i-want-a-different-cover-image-for-only-a-certain-story) to set the cover for the first story in the Anthology using the first story URL to effectively set the Anthology cover image.

</details>

Another option is:
### I want to Generate Covers for Anthologies Only.
(This is the setup JimmXinu uses.)
<details>
  <summary>Expand</summary>

To use this configuration, you will need to:
1. Install the [Generate Cover] plugin
1. Create or customize one GC setting that **does not** use {Current Cover}, instead using a static image or no image.
1. Note the names of your both your GC setting.  For this example, it are assumed to be `Anthology Cover`.

#### Settings:
- _Update Calibre Cover (from EPUB)_: **Yes, Always**
  - _Set Calibre Cover Only for New Books_: **Off**
- _Generate Calibre Cover_: **Yes, Always**
  - _Generate Covers Only for New Books_: **Off**
  - _Inject/update the generated cover inside EPUB_: **Off**
  - Which GC radio button: **Plugin Generate Cover** 
  - Generate Cover(Plugin) Settings:
     - _Default_: **Blank**
     - _Sites_: **Blank**
  - _Allow generate_cover_settings from personal.ini to override_: **On**
- In `personal.ini` add a `generate_cover_settings` setting:
```
[defaults]
generate_cover_settings:
 ${anthology}=>true=>Anthology Cover
```

#### These settings mean FanFicFare will:
1. Set the Calibre cover using the downloaded cover image for the story, if it found one, on every download and update. 
   - This will pick it up if the story cover changes.
   - When there isn't a cover image, the Title Page will be rendered.  See [Settings to Render Title Page when No Cover Image](#settings-to-render-title-page-when-no-cover-image) above.
1. GC is run on updates, using `generate_cover_settings` to select which GC setting.
   - But because there aren't any Default or Site GC settings selected, the *only* time GC will run is when `anthology`==`true`.
</details>


[878]:https://github.com/JimmXinu/FanFicFare/issues/878
[Generate Cover]:https://www.mobileread.com/forums/showthread.php?t=124219
[Modify ePUB]:https://www.mobileread.com/forums/showthread.php?t=154371