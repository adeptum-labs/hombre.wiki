# Networking

Plug in a cable and boot: Hombre asks the network for an address (DHCP) by
itself. Press **F12** and pick the **Network** tab to see it, or press `3`.

![The Network tab of the System screen](images/network-tab.png)

- **On** switches the wired network on and off (`o`).
- **Automatic** or **Manual** picks DHCP or your own address, netmask,
  gateway and DNS server (`a`). `Tab` steps through the fields, **Apply**
  or `Enter` takes them.
- The settings are kept on a writable boot stick. Without one, they last
  until the machine is switched off.

## Network cards

- virtio-net, as in QEMU.
- Broadcom BCM5787M, found in laptops of the Core 2 era. This driver is not
  yet confirmed on real hardware.
- Intel 4965AGN, a WiFi card.
- Intel Wi-Fi 6 AX200 (PCI 8086:2723), a WiFi card. This driver has **not
  yet been tried on a real card**.

## WiFi

Hombre joins open and WPA2-Personal networks with two cards:

| Card | Bands | Rates |
|---|---|---|
| Intel 4965AGN | 2.4 GHz | 802.11b and g |
| Intel Wi-Fi 6 AX200 | 2.4 and 5 GHz | 802.11a, b and g |

Neither does 802.11n, and the AX200 no 802.11ac or ax either.

**The AX200 driver has not yet been tried on a real card.** It is tested
against a software model of the card, so expect it to fail somewhere on the
first one.

Press **F12**, pick the **Network** tab and press `w` to switch the radio
on. Press `n` to look for networks, then Up and Down to pick one; `Enter`
joins an open network, and a WPA2 one asks for its password first. `r`
searches again, and **Forget network** drops the joined one.

![The list of WiFi networks](images/wifi-networks.png)

The networks found, with signal, channel and security.

![The password field under the list of networks](images/wifi-password.png)

A WPA2 network asks for its password. **Show** reveals what is typed.

![The Network tab with WiFi connected](images/wifi-connected.png)

Connected: the address, the signal strength and the channel.

When there is a writable boot stick, the joined network is kept on it.
What the stick holds is the key derived from the password, not the
password itself, so anyone with the stick can join that network.

`l` on the tab saves the log to the boot stick as `HOMBRE.LOG`, to read
after a card that stops.

Hombre cannot join WPA3-only networks, networks that require management
frame protection, networks with mixed TKIP or enterprise networks. With the
4965 it cannot join 5 GHz networks either.

### The AX200

- The driver is polled from the timer tick and uses no interrupts.
- The card says which channels it may use, for the world at large rather
  than for one country.
- When the card stops answering, Hombre restarts it. After three restarts
  within a minute it gives up on the card.
- The driver's own steps are logged, and so reach `HOMBRE.LOG`, only by the
  trace image, `make build/hombre-iwntrace.img`.

### Firmware and credits

The boot images carry Intel's firmware for both cards, unmodified and under
Intel's licence, in `firmware`. The AX200 runs `iwlwifi-cc-a0-77.ucode`.

- The AX200 driver is ported from OpenBSD's `iwx` (ISC, and Intel's
  BSD-3-Clause). Its notices are in `NOTICE.iwx`, which the images carry in
  `firmware` too.
- Parts of the 4965 driver are ported from OpenBSD's `iwn` (ISC, Damien
  Bergamini), and the AES code from OpenBSD (MIT, Thomas Pornin).

## Amiga programs

Hombre has its own `bsdsocket.library`, so there is no TCP/IP stack to
install. Programs can make TCP and UDP sockets, connect, listen, send,
receive, wait with `WaitSelect` and look up host names. Hombre answers
pings, but has no `ping` command of its own.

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
