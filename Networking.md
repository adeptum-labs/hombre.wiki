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
receive, wait with `WaitSelect` and look up host names.

AmiSSL and the AWeb browser work, over http and https. IRC clients have not
been tried; they need MUI.

![AWeb showing aminet.net over https](images/aweb.png)

## Setting up AWeb

Hombre ships none of these. Put them on your disk:

- **AWeb** 3.6, in a drawer assigned as `AWeb:`.
- **AmiSSL** 6, assigned as `AmiSSL:`. AWeb 3.6 also needs the library from
  AmiSSL 5, `amissl_v362.library`, in `LIBS:AmiSSL/`.
- The **ReAction** gadget classes AWeb uses, from ClassAct 3.3 or from your
  own AmigaOS 3.2 or 3.9.
- From your **Workbench** disk: `mathieeedoubbas.library`,
  `mathieeedoubtrans.library`, `locale.library`, `datatypes.library` and the
  datatypes.

Then, in your startup script:

    Assign LIBS: SYS:Classes ADD
    Assign AmiSSL: SYS:AmiSSL
    Assign AWeb: SYS:AWeb
    AddDataTypes REFRESH QUIET

Set the time zone in the Locale preferences to match the machine's clock, or
AmiSSL may call a new certificate "not yet valid".
