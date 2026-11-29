# MeshCore bridge for AREDN Raven

Raven can exchange messages with a local MeshCore LoRa mesh. One bridge on the AREDN LAN is enough for every Raven node on that network. Raven does not copy MeshCore traffic onward to Meshtastic.

The bridge has three parts:

1. A MeshCore repeater writes each received LoRa packet out a serial port, and transmits whatever packet bytes it is given on that port.
2. [MeshCore2Net](https://github.com/kn6plv/MeshCore2Net) on a Raspberry Pi copies those bytes to UDP multicast `224.0.0.69` port `4402`, and writes multicast packets back to the serial port. It does not decode MeshCore.
3. Raven on the AREDN node joins that multicast group, decrypts MeshCore text, and sends cleartext to other Raven nodes. Traffic leaving AREDN is encrypted again before it goes out on LoRa.

Official setup notes: [Raven MeshCore wiki](https://github.com/kn6plv/Raven/wiki/MeshCore). That page says the instructions are still incomplete.

## Wiring

![MeshCore bridge wiring](images/meshcore-bridge-wiring.jpg)

The Raspberry Pi 4 in the picture is a photograph of the board (Laserlicht, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)). The PoE HAT is drawn on the GPIO header.

| Cable | From | To | What it carries |
| --- | --- | --- | --- |
| Ethernet | AREDN node LAN jack | PoE injector DATA jack | LAN data |
| Ethernet | PoE injector POE jack | Raspberry Pi 4 RJ45 | LAN data and power |
| USB | Raspberry Pi USB-A | RAK19007 USB-C | Power and programming (`/dev/ttyACM0`) |
| 3-wire ribbon | Raspberry Pi GPIO | WisBlock UART1 | Packet serial (`/dev/ttyS0`, 115200 baud) |

Plug the powered Ethernet cable into the Pi's RJ45 jack. The PoE HAT takes power from the 4-pin header beside that jack.

The ribbon is 3.3 V UART. TX and RX are crossed. The firmware name says RS232, but this cable is not an RS-232 voltage port.

| Wire | Raspberry Pi | WisBlock UART1 |
| --- | --- | --- |
| TX | Pin 8, GPIO14 TXD | RX |
| RX | Pin 10, GPIO15 RXD | TX |
| GND | Pin 6, GND | GND |

Hardware used in the Raven guide: WisBlock base RAK19007, WisBlock core RAK4631 (RAK4630), a LoRa antenna, and a Raspberry Pi with a PoE HAT. USB programs the radio. The GPIO UART carries bridge packets.

## Parts

Prices are before tax and shipping. The WisBlock kit is the only range, so the list totals **$263 to $269**. A microSD card for the Pi is extra and is usually under $10.

Order the **US915** Arduino RAK4631, not the RUI3 board. The kit's small LoRa antenna is for the bench. The roof antenna replaces it. The pigtail is U.FL / MHF1 into the LoRa IPEX socket. An MHF4 plug and an RP-SMA connector will not fit.

| Part | Price | Source |
| --- | --- | --- |
| Raspberry Pi 4 Model B, 2GB | $70 | [Rokland](https://store.rokland.com/collections/raspberry-pi-products) |
| Raspberry Pi PoE+ HAT | $29 | [Adafruit](https://www.adafruit.com/product/5058) |
| Raspberry Pi PoE+ injector | $25 | [Raspberry Pi](https://www.raspberrypi.com/products/poe-plus-injector/) |
| WisBlock starter kit, RAK19007 + RAK4631 | $20–$26 | [RAKwireless](https://store.rakwireless.com/products/wisblock-starter-kit) |
| LMR-240, 25 ft, N-male to SMA-male | $51 | [Cable Assemblies Now](https://www.amazon.com/Cable-Assemblies-Now-Connector-Connection/dp/B07TMQ5D48) |
| U.FL to SMA-female pigtail, 8 in | $8 | [Proxicast](https://www.amazon.com/Proxicast-Low-Loss-Coaxial-Bluetooth-Antennas/dp/B09GJGNPQX) |
| 915 MHz outdoor antenna, N-female | $35 | [Rokland](https://store.rokland.com/products/low-profile-6-dbi-n-female-omni-outdoor-915-mhz-antenna-for-helium-rak-miner-2-nebra-indoor-syncrob-it-bobcat) |
| Lightning arrestor, N-male to N-female | $25 | [Rokland, RAK 910033](https://store.rokland.com/products/rakwireless-lightning-arrestor-n-male-n-female-0-2700-mhz-pid-910033) |
| **Total** | **$263–$269** | |

## Radio

Flash a serial-bridge image such as `RAK_4631_REPEATER_BRIDGE_RS232_SERIAL1`, then enable the bridge with [meshcore-cli](https://github.com/meshcore-dev/meshcore-cli):

```bash
meshcli -s /dev/ttyACM0 -r set bridge.enabled on
meshcli -s /dev/ttyACM0 -r set bridge.delay 500
meshcli -s /dev/ttyACM0 -r set bridge.source rx
meshcli -s /dev/ttyACM0 -r get public.key
```

`bridge.source rx` and the 500 ms delay mean Raven sees each packet as the radio received it, before the radio has added or removed itself from the path. Save the public key. Set frequency, bandwidth, spreading factor, and region so the node matches the local MeshCore mesh. The USB port may be `/dev/ttyACM0` or another `ttyACM` device.

## MeshCore2Net

On the Pi, as root, install Node.js with [nvm](https://github.com/nvm-sh/nvm#installing-and-updating), then:

```bash
cd /root
git clone https://github.com/kn6plv/MeshCore2Net.git
cd MeshCore2Net
./install.sh
```

The published daemon expects `/dev/ttyS0` and `eth0`. A frame is `0xC03E`, a 16-bit length, the packet, and a Fletcher-16 checksum. Matching frames are multicast. Multicast packets are written back to the serial port.

## Raven

Add this top-level key to `raven.conf.override`. `bridgekey` is the public key from `meshcli`.

```json
{
  "meshcore": {
    "bridgekey": "THE_PUBLIC_KEY_FROM_meshcli"
  }
}
```

Restart Raven:

```bash
/etc/init.d/raven restart
```

Raven uses the first bytes of that key as the bridge node hash, so it can tell which packets arrived through this radio.

## What crosses the bridge

Flood packets are accepted. Raven appends the bridge hash and its own hash, because the radio has not done that yet. Direct packets are kept only when the path is the bridge hash followed by Raven's own hash.

Raven turns these MeshCore payloads into messages:

- Adverts become Raven nodes. Chat nodes can be messaged. Repeaters, rooms, and sensors are recorded and marked unmessagable.
- Channel text is decrypted with the matching 16-byte channel key. The public MeshCore channel key is `8b3387e9c5cdea6ac9e5edbaa115cd72`. A channel named `#something` uses the first 16 bytes of `SHA-256("#something")`.
- Direct text is decrypted with the X25519 shared secret of the two Ed25519 keys. CLI-style direct text is ignored.
- Acks and returned paths are matched to messages Raven sent.

Group data, traces, multipart, control, and raw custom packets are ignored.

The other direction sends only when the Raven channel key is 16 bytes, or the message is a direct message to a known MeshCore public key. The default AREDN channel stays on AREDN. Outgoing text is capped at 150 characters. Longer channel messages are split and marked `(1/n)`. Channel messages go out as floods. Direct messages use a learned path when Raven has one.

On MeshCore, the AREDN node appears as a normal chat node. On AREDN, the same text is unencrypted and tagged with the bridge operator's callsign.
