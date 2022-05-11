Say you have an external buildroot repo, such as [buildroot.rockchip](https://github.com/flatmax/buildroot.rockchip). Now you want to add a new package to it. In effect you want to update [one of its config files](https://github.com/flatmax/buildroot.rockchip/blob/master/configs/rockpis_defconfig). The question becomes;

# How to update a buildroot config file to build a package

Here are some necessary bits of information about buildroot:
* `make menuconfig` will bring up the buildroot menu driven configuration utility.
* Buildroot maintains a temporary .config file in its root directory which menuconfig updates as you make changes.
* If you want to install a new package and aren't sure how to do it, you can save .config state, run `make menuconfig` and compare differences to work out what will tell buildroot to build the desired package.
* Now that target package is enabled, you can compare the updated .config file against the original .config file and find the line(s) to add to your external config file.

## The general approach

Go to your buildroot root directory : `cd buildroot`.
* Save state : `cp .config /tmp`
* Choose a new package to install : `make menuconfig'
* * The `/` key allows you to search for packages in menuconfig. In the list of packages, there will be locations in the buildroot menu to go to enable those packages. You have to manually travel there once you know where the package lives in the menu system.
* * The space key enables or disables a package. The left right arrow keys move the bottom menu, the up down and enter keys move the main menu.
* Once you've enabled the target package, you exit and save the .config file.
* To find out what you need to add to your external configuration file, compare the old and new .config files : `meld .config /tmp/.config`

## An example session

Say I wanted to add Upnp to the [RockPiS config file](https://github.com/flatmax/buildroot.rockchip/blob/master/configs/rockpis_defconfig).
* I copy the config file to /tmp. 
* Then I run `make menuconfig`.
* I search using the key `/` for upnp. A long list appears and right at the end of the list (using the up and down arrow keys to get to the end of the list) I see BR2_PACKAGE_MPD_UPNP_NPUPNP. This is the music player daemon choice to enable UPNP - a type of DLNA. It actually looks like this :

 Symbol: BR2_PACKAGE_MPD_UPNP_NPUPNP [=n]                                │  
  │ Type  : bool                                                            │  
  │ Prompt: npupnp                                                          │  
  │   Location:                                                             │  
  │     -> Target packages                                                  │  
  │ (4)   -> Audio and video applications                                   │  
  │         -> mpd (BR2_PACKAGE_MPD [=n])                                   │  
  │           -> UPnP (<choice> [=n])                                       │  
  │   Defined at package/mpd/Config.in:398                                  │  
  │   Depends on: <choice>                                                  │  
  │   Selects: BR2_PACKAGE_LIBNPUPNP [=n] && BR2_PACKAGE_MPD_CURL [=n]   

I know that the package MPD provides UPNP and it lives in the Target Packages->Audio and Video applications menu

* I navigate there and notice the following where MPD enabling should be possible :

     *** mpd needs a toolchain w/ C++, threads, wchar, gcc >= 8, h│ │  

Ok - so to be able to enable MPD I need to enable C++ and wchar at least. These options live in the toolchain section. I exit out to the root menu and choose the toolchain menu. I "Enable C++ support" and wchar is already enabled in this session. I then go back to the Target Packages->Audio and Video applications menu. mpd is now selectable.

* I enable mpd and it enables a choices menu "--->".
* I enter into the choices menu for mpd. I then find UPnP and enable pupnp.
* I exit and save.
* I then compare the two files : `meld /tmp/.config  .config`
* In meld I notice that I have to set the following buildroot config options :
* * BR2_INSTALL_LIBSTDCPP=y
* * BR2_PACKAGE_MPD=y
* * BR2_PACKAGE_MPD_UPNP_PUPNP=y
* I add those to my external config file by manually adding them at the bottom of [the file](https://github.com/flatmax/buildroot.rockchip/blob/master/configs/rockpis_defconfig).

Now I want to check that this worked and MPD/Upnp is enabled, so I soruce the config again - which rebuilds the .config file from scratch :
`source buildroot.rockchip.ext/setup.rockPiS.sh yourPath/buildroot`

I check .config for `BR2_PACKAGE_MPD_UPNP_PUPNP=y`. Oh no - it isn't there. So I check the meld comparison again and realise I should enable `BR2_TOOLCHAIN_BUILDROOT_CXX` rather then `BR2_INSTALL_LIBSTDCPP`. So I update my external config file and source the setup again : `source buildroot.rockchip.ext/setup.rockPiS.sh yourPath/buildroot`

I check .config for `BR2_PACKAGE_MPD_UPNP_PUPNP=y`. It is present.

To make the system I type `make`