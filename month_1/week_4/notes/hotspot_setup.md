
# Ubuntu Wi-Fi Hotspot Using a Single Wi-Fi Adapter

## 1. Objective

Configure an Ubuntu laptop to:

- Connect to an existing Wi-Fi network.
- Create a hotspot using the same physical Wi-Fi adapter.
- Share internet access with multiple devices.
- Automatically assign IP addresses to connected devices.
- Start and stop the hotspot manually using a single command.
- Keep the hotspot disabled by default at boot.

Commands:

```bash
sudo hotspot start
sudo hotspot stop
sudo hotspot restart
sudo hotspot status
```

## 2. Network Architecture

```text
                  INTERNET
                     |
                     |
             Office Wi-Fi Router
                     |
                     | Tarento-India
                     |
               Ubuntu Laptop
               wlp0s20f3
                     |
               IP Forwarding
                     |
                  NAT
                     |
                    ap0
               192.168.50.1
                     |
            Ubuntu-Test-Hotspot
                     |
             +-------+-------+
             |       |       |
           Phone   Phone   Laptop
             |       |       |
            .76     .77     .78
```

The additional client addresses are examples.

### Network interfaces

| Interface | Purpose |
|---|---|
| `wlp0s20f3` | Connects Ubuntu to office Wi-Fi |
| `ap0` | Virtual Wi-Fi access point |
| `lo` | Loopback interface |
| `docker0` | Docker bridge network |

The physical Wi-Fi adapter supports concurrent station and access-point operation in this tested configuration.

The office Wi-Fi connection uses the 5 GHz band, while the hotspot uses the 2.4 GHz band.

## 3. Technologies Used

| Component | Purpose |
|---|---|
| `iw` | Creates and configures virtual wireless interfaces |
| `ip` | Manages network interfaces and IP addresses |
| `hostapd` | Creates the Wi-Fi access point |
| `dnsmasq` | Provides DHCP to connected devices |
| `iptables` | Configures NAT and packet forwarding |
| `sysctl` | Enables IPv4 forwarding |
| NetworkManager | Manages the existing office Wi-Fi connection |
| systemd | Manages the hotspot services |
| Bash | Automates network setup and cleanup |

## 4. Install Required Packages

```bash
sudo apt update

sudo apt install -y \
    iw \
    hostapd \
    dnsmasq \
    iptables
```

NetworkManager and systemd were already installed on the laptop.

## 5. Create the Hotspot Configuration Directory

```bash
sudo mkdir -p /etc/hotspot
```

This directory stores the configurations for hostapd and dnsmasq.

## 6. Configure hostapd

Configuration file:

```text
/etc/hotspot/hostapd.conf
```

Edit using:

```bash
sudo vim /etc/hotspot/hostapd.conf
```

Configuration:

```ini
interface=ap0
driver=nl80211

ssid=Ubuntu-Test-Hotspot

hw_mode=g
channel=6

wpa=2
wpa_passphrase=TestHotspot123
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP

ieee80211n=1
wmm_enabled=1
```

### Explanation

| Setting | Purpose |
|---|---|
| `interface=ap0` | Wireless interface used by the hotspot |
| `driver=nl80211` | Linux wireless driver interface |
| `ssid` | Hotspot Wi-Fi name |
| `hw_mode=g` | Uses the 2.4 GHz band |
| `channel=6` | Selects Wi-Fi channel 6 |
| `wpa=2` | Enables WPA2 security |
| `wpa_passphrase` | Hotspot password |
| `wpa_key_mgmt=WPA-PSK` | WPA2 personal authentication |
| `rsn_pairwise=CCMP` | AES-based encryption |
| `ieee80211n=1` | Enables 802.11n capabilities |
| `wmm_enabled=1` | Enables wireless multimedia/QoS support |

### Performance improvement

Initially, the hotspot provided approximately 2 Mbps download speed.

After enabling:

```ini
ieee80211n=1
wmm_enabled=1
```

Observed speeds improved to approximately:

- Download: 12 Mbps
- Upload: 20 Mbps

These are observed results, not guaranteed speeds.

## 7. Configure dnsmasq

Configuration file:

```text
/etc/hotspot/dnsmasq.conf
```

Edit:

```bash
sudo vim /etc/hotspot/dnsmasq.conf
```

Configuration:

```ini
interface=ap0
bind-interfaces

port=0

dhcp-range=192.168.50.10,192.168.50.100,255.255.255.0,12h

dhcp-option=option:router,192.168.50.1

dhcp-option=option:dns-server,1.1.1.1
```

### Explanation

| Setting | Purpose |
|---|---|
| `interface=ap0` | Serves DHCP on the hotspot interface |
| `bind-interfaces` | Binds to the configured interface |
| `port=0` | Disables dnsmasq's own DNS server |
| `dhcp-range` | Assigns client IP addresses from the specified range |
| `option:router` | Tells clients their default gateway |
| `option:dns-server` | Tells clients which DNS server to use |

### IP address allocation

```text
Laptop hotspot gateway:
192.168.50.1

DHCP pool:
192.168.50.10 - 192.168.50.100

Subnet mask:
255.255.255.0

Subnet:
192.168.50.0/24
```

Multiple devices can connect, each receiving a different available IP address.

The DHCP pool contains 91 addresses, but actual simultaneous client capacity depends on hardware and network conditions.

## 8. Configure the Virtual Wi-Fi Interface

The laptop has one physical wireless adapter.

Physical interface:

```text
wlp0s20f3
```

Virtual hotspot interface:

```text
ap0
```

Manual interface creation:

```bash
sudo iw phy phy0 interface add ap0 type __ap
```

Prevent NetworkManager from managing the hotspot interface:

```bash
sudo nmcli device set ap0 managed no
```

Assign the gateway address:

```bash
sudo ip addr replace 192.168.50.1/24 dev ap0
```

Bring the interface up:

```bash
sudo ip link set ap0 up
```

Check:

```bash
iw dev ap0 info
ip -br addr show ap0
```

Expected wireless type:

```text
type AP
```

### Important troubleshooting finding

During repeated startup testing, `ap0` existed but had changed to:

```text
type managed
```

This caused:

```text
RTNETLINK answers: Device or resource busy
```

The working correction was:

```bash
sudo ip link set ap0 down
sudo iw dev ap0 set type __ap
sudo ip link set ap0 up
```

This correction was incorporated into the automation script.

Note that `UP` inside the interface flags indicates administrative activation. The operational state may still show `DOWN` or `NO-CARRIER` before hostapd activates the access point.

## 9. Enable IPv4 Forwarding

IPv4 forwarding allows Ubuntu to route packets between different networks.

Command:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

Expected:

```text
net.ipv4.ip_forward = 1
```

The automation script enables forwarding when the hotspot starts.

It does not disable forwarding when the hotspot stops, because other software such as Docker may also depend on it.

## 10. Configure NAT and Forwarding

The hotspot uses:

```text
192.168.50.0/24
```

The outgoing office Wi-Fi interface is:

```text
wlp0s20f3
```

### NAT rule

```bash
sudo iptables -t nat -A POSTROUTING \
    -s 192.168.50.0/24 \
    -o wlp0s20f3 \
    -j MASQUERADE
```

NAT translates client source addresses to the appropriate outgoing address of the Ubuntu laptop.

### Forward hotspot traffic

```bash
sudo iptables -I FORWARD 1 \
    -i ap0 \
    -o wlp0s20f3 \
    -s 192.168.50.0/24 \
    -j ACCEPT
```

### Allow established return traffic

```bash
sudo iptables -I FORWARD 2 \
    -i wlp0s20f3 \
    -o ap0 \
    -d 192.168.50.0/24 \
    -m conntrack \
    --ctstate ESTABLISHED,RELATED \
    -j ACCEPT
```

These rules allow connected devices to access the internet through the laptop.

They do not restrict forwarding to a single phone.

### UFW DHCP rule

Because UFW was enabled with restrictive default policies, DHCP traffic also required an inbound allowance:

```bash
sudo ufw allow in on ap0 proto udp \
    from any port 68 \
    to any port 67
```

This rule was configured during the manual setup.

It is not automatically removed by the hotspot stop script.

The forwarding rules created by the automation are removed when the hotspot stops.

## 11. Network Automation Script

File:

```text
/usr/local/sbin/hotspot-network
```

Edit:

```bash
sudo vim /usr/local/sbin/hotspot-network
```

Complete script:

```bash
#!/usr/bin/env bash
set -euo pipefail

AP_IF="ap0"
WAN_IF="wlp0s20f3"
SUBNET="192.168.50.0/24"
AP_IP="192.168.50.1/24"

add_rule() {
    local table="$1"
    shift

    if ! iptables -t "$table" -C "$@" 2>/dev/null; then
        iptables -t "$table" -I "$@"
    fi
}

remove_rule() {
    local table="$1"
    shift

    while iptables -t "$table" -C "$@" 2>/dev/null; do
        iptables -t "$table" -D "$@"
    done
}

start_network() {
    # Create the virtual Wi-Fi interface if missing.
    if ! ip link show "$AP_IF" &>/dev/null; then
        iw phy phy0 interface add "$AP_IF" type __ap
    fi

    # Prevent NetworkManager from controlling ap0.
    nmcli device set "$AP_IF" managed no

    # Ensure the interface is in AP mode.
    ip link set "$AP_IF" down
    iw dev "$AP_IF" set type __ap

    # Assign the hotspot gateway IP.
    ip addr replace "$AP_IP" dev "$AP_IF"
    ip link set "$AP_IF" up

    # Enable IPv4 forwarding.
    sysctl -w net.ipv4.ip_forward=1 >/dev/null

    # NAT.
    add_rule nat POSTROUTING \
        -s "$SUBNET" -o "$WAN_IF" -j MASQUERADE

    # Forward outgoing hotspot traffic.
    add_rule filter FORWARD \
        -i "$AP_IF" -o "$WAN_IF" \
        -s "$SUBNET" -j ACCEPT

    # Permit established return traffic.
    add_rule filter FORWARD \
        -i "$WAN_IF" -o "$AP_IF" \
        -d "$SUBNET" \
        -m conntrack \
        --ctstate ESTABLISHED,RELATED \
        -j ACCEPT
}

stop_network() {
    # Remove forwarding rules.
    remove_rule filter FORWARD \
        -i "$AP_IF" -o "$WAN_IF" \
        -s "$SUBNET" -j ACCEPT

    remove_rule filter FORWARD \
        -i "$WAN_IF" -o "$AP_IF" \
        -d "$SUBNET" \
        -m conntrack \
        --ctstate ESTABLISHED,RELATED \
        -j ACCEPT

    # Remove NAT rule.
    remove_rule nat POSTROUTING \
        -s "$SUBNET" -o "$WAN_IF" -j MASQUERADE

    # Delete the virtual access point interface.
    if ip link show "$AP_IF" &>/dev/null; then
        ip link set "$AP_IF" down
        iw dev "$AP_IF" del
    fi
}

case "${1:-}" in
    start)
        start_network
        ;;
    stop)
        stop_network
        ;;
    *)
        echo "Usage: $0 {start|stop}" >&2
        exit 1
        ;;
esac
```

Make executable:

```bash
sudo chmod +x /usr/local/sbin/hotspot-network
```

Check Bash syntax:

```bash
sudo bash -n /usr/local/sbin/hotspot-network
```

## 12. Main systemd Service

File:

```text
/etc/systemd/system/hotspot.service
```

Configuration:

```ini
[Unit]
Description=Ubuntu Wi-Fi Hotspot
Wants=NetworkManager.service
After=NetworkManager.service

Wants=hotspot-hostapd.service hotspot-dnsmasq.service
Before=hotspot-hostapd.service hotspot-dnsmasq.service

[Service]
Type=oneshot
RemainAfterExit=yes

ExecStart=/usr/local/sbin/hotspot-network start
ExecStop=/usr/local/sbin/hotspot-network stop

[Install]
WantedBy=multi-user.target
```

### Explanation

- `Wants=` requests startup of the associated services.
- `After=` specifies ordering relative to NetworkManager.
- `Before=` ensures network preparation precedes the hotspot components.
- `Type=oneshot` runs the setup script as a finite operation.
- `RemainAfterExit=yes` keeps the service logically active after setup completes.
- `ExecStart=` prepares the network.
- `ExecStop=` cleans up the network.
- `[Install]` provides the optional boot enablement configuration.

The main service is deliberately disabled for automatic boot startup.

## 13. hostapd systemd Service

File:

```text
/etc/systemd/system/hotspot-hostapd.service
```

Configuration:

```ini
[Unit]
Description=Hostapd for Ubuntu Hotspot
Requires=hotspot.service
After=hotspot.service
PartOf=hotspot.service

[Service]
Type=simple
ExecStart=/usr/sbin/hostapd /etc/hotspot/hostapd.conf
Restart=on-failure
RestartSec=3
```

### Purpose

Starts the Wi-Fi access point after the network has been prepared.

`PartOf=hotspot.service` allows stop/restart operations on the parent service to propagate to this service.

## 14. dnsmasq systemd Service

File:

```text
/etc/systemd/system/hotspot-dnsmasq.service
```

Configuration:

```ini
[Unit]
Description=DHCP Server for Ubuntu Hotspot
Requires=hotspot.service hotspot-hostapd.service
After=hotspot.service hotspot-hostapd.service
PartOf=hotspot.service

[Service]
Type=simple
ExecStart=/usr/sbin/dnsmasq --no-daemon --conf-file=/etc/hotspot/dnsmasq.conf
Restart=on-failure
RestartSec=3
```

### Purpose

Starts the DHCP server after the hotspot network and access point services have started.

The `--no-daemon` option keeps dnsmasq in the foreground so systemd can supervise its process.

## 15. Reload systemd

After modifying systemd unit files:

```bash
sudo systemctl daemon-reload
```

Validate:

```bash
sudo systemd-analyze verify \
    /etc/systemd/system/hotspot.service
```

During testing, an unrelated warning appeared:

```text
Unknown key name 'RestartMode' in section 'Service'
```

This warning originated from the existing snapd service, not the hotspot configuration.

## 16. Hotspot Command Script

File:

```text
/usr/local/sbin/hotspot
```

Configuration:

```bash
#!/usr/bin/env bash
set -euo pipefail

case "${1:-}" in
    start)
        systemctl start hotspot.service
        echo "Hotspot started."
        ;;

    stop)
        systemctl stop hotspot.service
        echo "Hotspot stopped."
        ;;

    status)
        systemctl status \
            hotspot.service \
            hotspot-hostapd.service \
            hotspot-dnsmasq.service \
            --no-pager
        ;;

    restart)
        systemctl stop hotspot.service
        systemctl start hotspot.service
        echo "Hotspot restarted."
        ;;

    *)
        echo "Usage: hotspot {start|stop|restart|status}"
        exit 1
        ;;
esac
```

Make executable:

```bash
sudo chmod +x /usr/local/sbin/hotspot
```

Because `/usr/local/sbin` is in the administrative command search path, the command can be invoked as:

```bash
sudo hotspot start
```

## 17. Disable Automatic Startup

The hotspot should start only when explicitly requested.

Ensure the main service is disabled:

```bash
sudo systemctl disable hotspot.service
```

The component services do not have `[Install]` sections.

Their expected enablement states are:

```text
hotspot.service           disabled
hotspot-hostapd.service   static
hotspot-dnsmasq.service   static
```

`static` means a service cannot be independently enabled through a normal `[Install]` configuration. It can still start through systemd dependencies.

The main service explicitly declares its dependencies using `Wants=`.

## 18. Start and Stop the Hotspot

### Start

```bash
sudo hotspot start
```

Expected:

```text
Hotspot started.
```

Check:

```bash
systemctl is-active \
    hotspot.service \
    hotspot-hostapd.service \
    hotspot-dnsmasq.service
```

Expected:

```text
active
active
active
```

### Stop

```bash
sudo hotspot stop
```

Expected:

```text
Hotspot stopped.
```

Check again:

```bash
systemctl is-active \
    hotspot.service \
    hotspot-hostapd.service \
    hotspot-dnsmasq.service
```

Expected:

```text
inactive
inactive
inactive
```

Both operations were successfully tested.

## 19. Verify Networking

Check the hotspot interface:

```bash
iw dev
ip -br addr show ap0
```

Check forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Check NAT:

```bash
sudo iptables -t nat -S POSTROUTING
```

Check forwarding rules:

```bash
sudo iptables -S FORWARD
```

Check DHCP logs:

```bash
sudo journalctl \
    -u hotspot-dnsmasq.service \
    -n 30 --no-pager
```

Check access point logs:

```bash
sudo journalctl \
    -u hotspot-hostapd.service \
    -n 30 --no-pager
```

Check all service statuses:

```bash
sudo hotspot status
```

## 20. Problems Encountered and Solutions

### Problem 1: Hotspot interface was in managed mode

Observed:

```text
type managed
```

Instead of:

```text
type AP
```

This caused an interface activation failure:

```text
RTNETLINK answers: Device or resource busy
```

Solution:

```bash
sudo ip link set ap0 down
sudo iw dev ap0 set type __ap
```

The automation now applies the AP mode explicitly.

### Problem 2: Low hotspot speed

Initially, download speed was approximately 2 Mbps.

Solution:

```ini
ieee80211n=1
wmm_enabled=1
```

This improved observed performance.

### Problem 3: Component services stopped starting

After disabling the component services, systemd removed dependency symlinks from:

```text
/etc/systemd/system/hotspot.service.wants/
```

Solution:

Add explicit dependencies to the main service:

```ini
Wants=hotspot-hostapd.service hotspot-dnsmasq.service
Before=hotspot-hostapd.service hotspot-dnsmasq.service
```

This allows the component services to start whenever the main hotspot service starts, without enabling the hotspot at boot.

### Problem 4: Firewall forwarding restrictions

UFW and existing firewall rules restricted traffic forwarding.

Solution:

- Permit DHCP requests on `ap0`.
- Add NAT for the hotspot subnet.
- Add outgoing forwarding rules.
- Allow established return traffic.

The automation removes its NAT and forwarding rules when the hotspot stops.

## 21. Final Test Results

| Test | Result |
|---|---|
| Create virtual AP interface | Passed |
| Change interface to AP mode | Passed |
| Start hostapd | Passed |
| Start dnsmasq | Passed |
| Assign DHCP address to phone | Passed |
| Share internet during manual testing | Passed |
| Start hotspot using custom command | Passed |
| Stop hotspot using custom command | Passed |
| Stop all three systemd services | Passed |
| Restart after interface-mode fix | Passed |
| Verify hotspot remains off after reboot | Not yet tested |
| Verify internet access after final unit changes | Not yet confirmed |

## 22. Important Notes

- The hotspot shares an existing Wi-Fi connection through the same physical wireless adapter.
- Not all Wi-Fi adapters support concurrent client and AP operation.
- The hotspot can support multiple client devices, subject to hardware limitations.
- The hotspot uses a separate private IPv4 subnet.
- The office Wi-Fi remains managed by NetworkManager.
- The automation removes only the hotspot-specific NAT and forwarding rules that match its configuration.
- Existing Docker firewall rules should not be flushed.
- IPv4 forwarding remains enabled after hotspot shutdown.
- The UFW DHCP allowance remains configured.
- The hotspot password should be changed from the test value before regular use.
- Sharing a managed office network should follow the organization's network and security policies.

## 23. Key Learnings

This project provided practical experience with:

1. Linux network interfaces and virtual wireless devices.
2. Station mode versus access point mode.
3. Wi-Fi authentication and access point management using hostapd.
4. DHCP address allocation using dnsmasq.
5. IPv4 subnetting, gateways, and routing.
6. NAT and packet forwarding using iptables.
7. UFW firewall behavior.
8. Bash automation and cleanup.
9. systemd service dependencies and lifecycle management.
10. Network troubleshooting using Linux commands and system logs.

## 24. Final Outcome

Built a manually controlled Ubuntu Wi-Fi hotspot that uses a single wireless adapter to maintain an existing Wi-Fi connection while providing a separate wireless network for client devices.

The solution integrates hostapd, dnsmasq, Linux IP forwarding, iptables NAT, Bash automation, and systemd services.

The hotspot can be started and stopped with:

```bash
sudo hotspot start
sudo hotspot stop
```
