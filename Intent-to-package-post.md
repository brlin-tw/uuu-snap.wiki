## Note
This template should only be used when you already have a runnable devmode snap ready for the upstream to testrun.

## References
* [Add snapcraft support by popey · Pull Request #361 · sharkdp/fd](https://github.com/sharkdp/fd/pull/361)

## Maintenance
* [Link to ITP post](https://github.com/NXPmicro/mfgtools/issues/221)

## Intent to package: Snaps are universal Linux packages
Dear maintainer(s), 

[Snaps are universal Linux packages](https://snapcraft.io) that can be installed and run on many GNU+Linux distributions with ease.  I've been following the [Snapcrafters](https://forum.snapcraft.io/t/join-snapcrafters/1325) instructions and [have built a working snap on the Snap Store](https://snapcraft.io/universal-update-utility), you may try it by running the following commands after [installing snapd](https://docs.snapcraft.io/installing-snapd/6735):
 
```
sudo snap install --channel=beta universal-update-utility
sudo snap connect universal-update-utility raw-usb
universal-update-utility -H
# sudo snap alias universal-update-utility uuu
# uuu -H
```

I'm also looking forward to working with you to make the packaging work upstream (if you're interested).  You may want to check out the current [packaging recipe](https://github.com/Lin-Buo-Ren/uuu-snap), the [documentation](https://docs.snapcraft.io), registering a developer account on the [Snap Store](https://snapcraft.io/store), and [get in touch with us](https://forum.snapcraft.io) to transfer the work under your control.

Thanks for your time and attention.