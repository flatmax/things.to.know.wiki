Say you have an external buildroot repo, such as [buildroot.rockchip](https://github.com/flatmax/buildroot.rockchip). Now you want to add a new package to it. In effect you want to update [one of its config files](https://github.com/flatmax/buildroot.rockchip/blob/master/configs/rockpis_defconfig). The question becomes;

# How to update a buildroot config file to build a package

Here are some necessary bits of information about buildroot:
* `make menuconfig` will bring up the buildroot menu driven configuration utility.
* Buildroot maintains a temporary .config file in its root directory which menuconfig updates as you make changes.
* If you want to install a new package and aren't sure how to do it, you can save .config state, run `make menuconfig` and compare differences to work out what will tell buildroot to build the desired package.
* Now that target package is enabled, you can compare the updated .config file against the original .config file and find the line(s) to add to your external config file.

## An example session

Go to your buildroot root directory : `cd buildroot`.
* Save state : `cp .config /tmp`
* Choose a new package to install : `make menuconfig'
* * The `/` key allows you to search for packages in menuconfig. In the list of packages, there will be locations in the buildroot menu to go to enable those packages. You have to manually travel there once you know where the package lives in the menu system.
* * The space key enables or disables a package. The left right arrow keys move the bottom menu, the up down and enter keys move the main menu.
* Once you've enabled the target package, you exit and save the .config file.
* To find out what you need to add to your external configuration file, compare the old and new .config files : `meld .config /tmp/.config`