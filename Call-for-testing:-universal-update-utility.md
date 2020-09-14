## Maintenance
* [The Snapcraft Forum](https://forum.snapcraft.io/t/call-for-testing-universal-update-utility/19952)
* [Reddit r/ubuntu subreddit](https://www.reddit.com/r/Ubuntu)

## Call for testing: Universal Update Utility
I would like to announce a call of testing for the Universal Update Utility snap.  Universal Update Utility is a Freescale/NXP I.MX Chip image deploy tool.

![Screenshot, use Staticaly service to host one](https://cdn.statically.io/gh/Lin-Buo-Ren/uuu-snap/c0ef0cc0/snap/local/screenshots/carbon-help.png)

## How to install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/universal-update-utility)

or, in a terminal: 

    # Install the snap #
    sudo snap install --channel=beta universal-update-utility
    #sudo snap install universal-update-utility

    sudo snap alias universal-update-utility uuu
    
    # Connect the snap to essential security confinement interfaces #
    ## Allow the snap to communicate to USB devices with custom protocol ##
    sudo snap connect universal-update-utility:raw-usb
    
    # Connect the snap to optional security confinement interfaces #
    ## Allow the snap to access files under /media ##
    sudo snap connect universal-update-utility:removable-media


## What to test
* Can you properly launch the application?
* Can you flash your device using this snap without issues?
* Do you notice any problems during running the application?

## How to contribute
Here's the source repository of the snap: <https://github.com/Lin-Buo-Ren/uuu-snap/issues>
