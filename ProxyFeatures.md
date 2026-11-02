FanFicFare has the ability to use different proxy programs to do
web requests.  These proxies use headless browser instances to work
around certain blocking and browser verification issues, primarily
Cloudflare.

Proxy settings overrides `use_cloudscraper`, but `use_browser_cache` (and `use_browser_cache_only`) are still applied, even if a proxy is configured.  So a user can configure both, using the saved browser cache version when available, and the proxy when it's not.  Only one proxy may be used at a time, but which one can be selected by site.

**Note**: I consider installing and running the proxy programs outside the scope of what I, personally, support.  Please address such questions and issues in the respective proxy project.

# nsapa's fanfictionnet_ff_proxy

The first is [fanfictionnet_ff_proxy], made by @nsapa.  It was specifically made for FanFicFare and fanfiction.net, but there has been at least one report of it working with other story sites.

See @nsapa's [fanfictionnet_ff_proxy] page for how to install and run the proxy.

You configure the proxy in `personal.ini` like this:
```
[www.fanfiction.net]
use_nsapa_proxy:true
# option settings, these are the defaults:
#nsapa_proxy_address:127.0.0.1
#nsapa_proxy_port:8888
```

# FlareSolverr

FlareSolverr is a general purpose proxy server to bypass Cloudflare protection.

See the [FlareSolverr] project page for how to install and run the proxy.

**Note**: FlareSolverr v2 and newer are better able to handle newer Cloudflare challenges, but remove the ability to download binary image files.  At the time of this writing (Nov 2021), you need to use Flaresolverr [v1.2.9](https://github.com/FlareSolverr/FlareSolverr/releases/tag/v1.2.9) to get images through FlareSolverr.

FlareSolverr proxy has been seen to work with FanFicFare on several sites that block FFF directly, including: 
- fanfiktion.de
- fimfiction.net
- scribblehub.com
- quotev.com

(fanfiction.net and fictionpress.com don't work even with FlareSolverr anymore and need the [Browser Cache Feature] instead.)

It has also been seen to **not** work with login on XenForoForum sites, including: forums.spacebattles.com, forums.sufficientvelocity.com, forum.questionablequesting.com, etc.

**NOTE: I have found it helps with FlareSolverr for fanfiction.net if you first visit a story URL in browser and wait for the CloudFlare verification to finish _before_ trying to use FFF and FlareSolverr.**
(This advice may be out of date.)

You configure the proxy in `personal.ini` like this, changing the site section as desired:
```
[www.fanfiction.net]
use_flaresolverr_proxy:true
# option settings, these are the defaults:
#flaresolverr_proxy_address:localhost
#flaresolverr_proxy_port:8191
#flaresolverr_proxy_protocol:http
```

# Camoufox

Starting in Calibre v9.16, Calibre itself uses [Camoufox] to fetch pages for certain new feed and metadata downloads.  Calibre automatically downloads, installs and runs Camoufox as needed.

FanFicFare can take advantage of that Calibre functionality to use Camoufox to fetch pages.  First implemented as a way to access RoyalRoad, see [#1444](https://github.com/JimmXinu/FanFicFare/issues/1444).

Camoufox (in FFF plugin) has the big advantage not needing the user to do anything but change their `personal.ini` settings.

Camoufox has been see to work with:
- RoyalRoad (albeit with occasional errors)
- fanfiction.net
- AO3 (limited testing due to site outage)

It has also been seen to **not** work with XenForoForum sites, including: forums.spacebattles.com, forums.sufficientvelocity.com, forum.questionablequesting.com, etc.

```
[www.royalroad.com]
use_camoufox:true
# Or, if you have trouble downloading images, instead try:
#use_camoufox:directimages

# and optionally:
#do_camoufox_warmup:true
```

**Not currently available in FanFicFare Python CLI.**

Depending on how well this works, I may add it later.  But right now, we rely on a lot of Calibre code for Camoufox.

It can be used via Calibre's CLI to run the FFF plugin as a CLI:
`calibre-debug -r FanFicFare -- <FFF options, urls, etc>`


[fanfictionnet_ff_proxy]: https://github.com/nsapa/fanfictionnet_ff_proxy
[FlareSolverr]: https://github.com/FlareSolverr/FlareSolverr
[Camoufox]: https://camoufox.com/
[Browser Cache Feature]: https://github.com/JimmXinu/FanFicFare/wiki/BrowserCacheFeature

