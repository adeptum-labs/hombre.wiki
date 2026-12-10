# Networking

Plug in a cable and boot: Hombre asks the network for an address (DHCP) by
itself. Press **F12** and pick the **Network** tab to see it, or press `3`.

![The Network tab of the System screen](images/network-tab.png)

- **On** switches the wired network on and off (`o`).
- **Automatic** or **Manual** picks DHCP or your own address, netmask,
  gateway and DNS server (`a`). `Tab` steps through the fields, **Apply**
  or `Enter` takes them.
- The settings last until the machine is switched off.

## Network cards

- virtio-net, as in QEMU.
- Broadcom BCM5787M, found in laptops of the Core 2 era. This driver is not
  yet confirmed on real hardware.

There is no WiFi yet.

## Amiga programs

Hombre has its own `bsdsocket.library`, so there is no TCP/IP stack to
install. Programs can make TCP and UDP sockets, connect, listen, send,
receive, wait with `WaitSelect` and look up host names. Web browsers and IRC
clients have not been tried yet.
