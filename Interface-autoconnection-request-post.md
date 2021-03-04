## Maintenance
* [x] [The `store-requests` topic category in the Snapcraft Forum](https://forum.snapcraft.io/t/interface-auto-connect-request-for-the-universal-update-utility-snap/23125)

## Interface auto-connect request for the universal-update-utility snap
Dear @reviewers, I would like to request the following interface auto-connections for <https://snapcraft.io/universal-update-utility> according to the [process for aliases, auto-connections, and tracks](https://forum.snapcraft.io/t/process-for-aliases-auto-connections-and-tracks/455).

| Interface Name | Reasoning |
| :-: | :-: |
| `home`<br>(with `read` attribute set to `all`) | This utility is normally required to be run as root(to access the target USB device for programming), and it also needs to read program scripts/resource normally stored in the user's home directory which requires `read: all` to access.<br><br>Refer <https://forum.snapcraft.io/t/libusb-application-cant-access-device-even-after-the-raw-usb-interface-is-connected/23069/5> for an actual use case. |

Thanks in advance.
