# Notes
As the lab grows and continues, this is intended to be a log of changes and experiences
### A line in the sand, change required 250410
#### Frustrating
We had it all figured out. The OCU1 input could handle the SATA stuff. Then it couldn't.

I ended up with a sweet server and no storage. I even spent $100 having a special cable overnighted to me. 

It didn't work.

Removed the GPU, sent it to "yet to be built" gaming PC. ORDERD an enterprise grade HBA.

I really wanted that GPU for transcoding and hosting local AI. ... I will now be forced to build an epic AI machine. 

Work harder, more is required. Adapt, forgive your mistakes.

Proxmox installed. All is well.

# A true measure of speed 250510

## 📅 2025-05-10 — Network Adapter Upgrade & Speed Test

### 🛠️ Hardware Upgrade
- Replaced old USB-C Gigabit Ethernet adapter (limited to 1 Gbps) with:
  - **Belkin USB-C to 2.5Gb Ethernet Adapter**
  - Detected by macOS as: `USB 10/100/1G/2.5G LAN`
  - Uses Realtek RTL8156B chipset
  - Fully plug-and-play on macOS (no drivers needed)

### ✅ Objective
Upgrade my MacBook Pro M4's network connection to utilize the full 2.5 Gbps bandwidth supported by my home network and switch.

---

### 🧪 Testing Procedure

#### Tool Used:
- [`iperf3`](https://iperf.fr/) for direct network throughput testing

#### Install Command:
```bash
brew install iperf3  # on macOS
sudo apt install iperf3  # on Proxmox (Debian-based)
```
# Bonding the bridge 250417
## 🛠️ Server Network Bonding Adventure – April 17, 2025

### Goal
Bond both 2.5GbE ports on the Proxmox server using LACP (802.3ad) for link aggregation and load balancing through the managed TP-Link switch.

---

### 🔄 Timeline

- **Initial Setup**: Proxmox server had two LAN ports connected to the switch, with one in use via `vmbr0`.
- **Objective**: Combine both NICs into a single `bond0` interface and route `vmbr0` through the bond for redundancy and improved throughput.
- **Problem #1**: Couldn’t create bond via GUI — NIC was already in use.
- **Tried to detach NIC** from bridge live — temporarily lost GUI access.
- **Recovery**: Used IPMI (ASRock Rack BMC) to log into the shell, manually restored `vmbr0` to use a single NIC.
- **Attempted bonding again**, but couldn’t assign ports since they were still in use.
- **Solved** by editing `/etc/network/interfaces` manually in IPMI:
  - Defined `bond0` with both NICs
  - Attached `bond0` to `vmbr0`
  - Ensured `bonding` module was loaded
- **Configured LACP on TP-Link switch**:
  - Created LAG group
  - Set mode to LACP Active
  - Assigned correct ports
- **Rebooted** and verified bond with:
  ```bash
  cat /proc/net/bonding/bond0
  ```
  # Cisco Catalyst 9105AX-B 250610
  Cisco products are some of the finest build routers and switches I've worked with. Granted, they come with a price tag and a not so gently sloping learning curve.

Today I linked and flashed a new firmware to turn my AP into an EWC AP. This allows me to configure one AP for the network. Then if I add another AP, once it detects the EWC AP it will mimic it's configuration. This saves a lot of time and speaks a lot to the value of buying in to Cisco.

Since if been away...a couple weeks...I've build a home router to replace the bullshit bot shitshow ASUS routers I just spend $1000 on converting my home into....
I bought a really sweet used Cisco catalyst switch, which has POE....That I never knew I needed, but am now greatful to have.
I bought a Cisco router to learn on.

I'll go deeper into that at another time. My focus has also shifted and intensified. I passed the ITF+ and will not be gunning for Network+ and CCNA within the next year, while finishing my bachelor's degree in IT Data Networking and Security.

sudo shutdown now
# Daily Log 250406 VLANS Done
I spent so much time messing with the 3d printer and thinking through the vlans, I maxed a total of 3.5 hours of sleep. This has become my daily average. 

I'm exhausted.

Finalized home network segmentation and configuration. I was having an issue getting the network printer back online. Curcial as we use it for business purposes. It is now on a new network and can be recognized by phones and laptops, wired and wireless alike. 

Looking back I overthunk the whole process. I wanted VLANs but really it ended up network segmentation. I invested heavily in a new managed switch. I may end up running a second internet service for redundancy and effectiveness. 

One reason is for the website hosting that you're likely reading this on right now....

I'm dying (and nervous) to get the server online. NAS parts are inbound currently.

...I ended up order an additional motherboard.... Perhaps I'll build a gaming computer...😎
# Home network 250406
Today I spent a lot of time enhancing the home network in preparation for bringing the custom server online. It is essential that this be completed first, though the server has been physically assembled for over 24 hours. Obviously, it is possible something has been connected incorrectly. I decided though to complete the foundation of the network before building on it. 

I have an issue with being overzealous.

I love to put the cart before the horse. At least I have vision? 

Do not apply restrictive or really any metrics at the switch level before installing remote APs. This can prevent the complete setup of the AP during installation.

I had to renegotiate level 3 access and restrictions IoT initialize level 1 equipment. 

Also, when settijf up an AP, choose to use either the wifi or LAN method of connection. Not both. As you may be attempting to log in to a router that you aren't intending to log in to.

Took a break and set up my first 3D printer today. Came in handy as I was able to print a bracket for mounting a new AP to the wall. Success.
# I could never 250426
## be an app developer
the amount of time I spend today and yesterday finding a simple and effective applciation to operate as a cloud server. 

## i ditched
nextcloud. I believe in keeping things simple. there is no need to have a self hosted cloud service that has a bunch of apps that I'll never use. First, because I'm already using something better. Secondly, I dont want to learn the nuance of whatever your app brings additional to the better app i'm already using. 

### but most
importantly, NextCloud breaks too easily. Have to make an adjustment to your LAN that forces new IPs to be issuad? NexCloud breaks. Get a new ISP, or in, in my case, bring on a secondary ISP for increased speed, while moving the original ISP to backup/secondary? NextCloud breaks. I'm out. Having to change a couple things when an network issue occurs, fine. Having to hack a config, yaml, yml, php, and other, I'm out. If its that complicated, it's not simple enough for longevity. 

Seafile in, NextCloud out. 16 hours invested. Far too much for such a simple thing.

### self hosted cloud up and running
# I'm Finally Unbound 250509
# ✅ Pi-hole + Unbound in Separate Ubuntu LXC Containers (Dockerized)

## 🧠 Goal

Set up **Pi-hole** and **Unbound** in **separate Ubuntu LXC containers** on Proxmox, using Docker for isolation and portability. Pi-hole handles ad-blocking, and Unbound serves as a **recursive DNS resolver** for privacy and independence from third-party DNS.

---

## 🏗️ Architecture

```text
Client Device
    ↓
Pi-hole (Ubuntu LXC, Docker)
    ↓
Unbound (Ubuntu LXC, Docker)
    ↓
Root DNS Servers
```
# Iperf3 server 250513
how to:

- Set up an iperf3 server in Docker
    
- Run client tests from other devices on your network
    
# Network Speed Testing with `iperf3` and Docker

This guide documents how to deploy an `iperf3` server using Docker on a home server and run client performance tests from devices around the network.

---

## 📦 Setting Up the `iperf3` Server in Docker

1. **Pull the Docker image and run the container:**

   ```bash
   docker run -d \
     --name=iperf3-server \
     -p 5201:5201 \
     networkstatic/iperf3 -s
   ```
   # On PC Gaming 240420
   ## I never would’ve…
Thought that of gaming always so much more involved than council gaming. 

### Growing up 
I never had the money to get into gaming in general. When I was young we got the NES the second year after its release… and if I’m not mistaken my uncle shared it with me, and it wasn’t actually mine. But it was the best!! 8bit beep boops and all! Anyone who says Super Mario Brothers 3 wasn’t the best Super Mario Brothers is wrong.

## Fast forward 
To when I could make my own money (I was 26…not young lol) I got into an Xbox One… don’t get it twisted, there was an Sega, N64 and a busted PS1 before this, but there was a very large gap between then and the newness of Xbox One… the upgrade between my initial NES love and the Xbox One were an astronomical leap! And now having made the jump from a PS5 to a custom PC, the amazing bewilderment continues!

### I’ve always had an issue
with buying cheap just to have. My motto was always, “buy once, cry once” and it typically pays off. The side effect is that concessions must be made, meals skipped, light necessities going unbought, to afford going cheap for the sake of replacing again. And with this PC build I think I’m at it again.

# Specs
-nVidia GeForce 5070 Ti OC GPU
-AMD Ryzen 5 7600x CPU
-ASUS TUF Gaming B650-PLUS-WiFi Mboard
-CORSAIR Vengeance DDR 5 2x16gb RAM
-Samsung 990 Pro SSD m.2 NVMe 4TB
-AMD Wraith PRIZM ARGB CPU cooler
-MUSETEX ATX 6 PWN ARGB case
-Redragon K552 keyboard 
-Redragon M612 mouse 
-ASUS TUF Gaming VG27AQ 1440p Monitor 

## Building
this pc was a ton of fun! I didn’t intend to, but I accidentally bought a second motherboard when I was building the NAS that I felt bad returning it… so I build a gaming and light AI model PC! The big case made wiring everything a cinch. And having been my 3rd computer build in the past 3 weeks, it was nice to have this experience to reconfirm what I had already learned. The chipset came with multi heat sinks build in, for the storage drives which were nice. With native WiFi 6, (and after having upgraded my home WiFi to 6) I knew I wasn’t going to have any issues with latency. 

## I learned 
how to develop a computer for performance. Yes, the BIOS made it easy, but over clocking the CPU, optimizing the RAM config, properly adjusting fan usage for prime cooling, and tuning the GPU and monitor output were valuable. 

## software 
I’m a big fan of Linux based OS, so naturally I went with Pop!OS. It’s a fast and easily optimized OS that focuses on gaming and Ai, exactly what I was looking for! A minor hang up came about soon after booting. The GPU required a software update, which populated as a notification in the GUI. I have now learned to never trust that on Linux and continue to rely on sudo apt update && sudo apt upgrade -y. During the reboot the OS hung and had to refresh from a boot disk…weird, but fortunately an OS refresh fixed it without having to start over. 

I went with steam as the game provider as the interface is intuitive, the games are cheap, and I can download and use rather multiple times rather than having to clutter and crowd local storage. After some very light tuning Cyberpunk 2077 knocked my socks off! It’s truly amazing how far we’ve come graphically, and I’m super glad I took the plunge.

## i have this super cool gaming pc...it can also host a local AI hmmm...my wheels are spinning
# Speedtest Tracker 250515
## Self-hosting
gives me the feeling like i'm Neo in the classic docu-drama The Matrix (1999), where we attempt to find the truth and take control of our lives. It is the way of the future for those who need freedom. 

## granted
its only an internet speed test tracker that is hosted on my home server... but its automated and provides the nerdy network based metrics that make me happy.

# this
is the second or so time I've set up and configured an app in docker-compose (legit the best) without assistance from anything else but source documents and youtube. It may not be a big deal to the big brain reading this, but its a huge milestone for me.

# Too much flavor 250407
Sometimes, most of the time, I overthink everything.

In the persuit of a fantastic home network I opted for so much redundancy that it cost money..

There is no need for an extra router segregating specific traffic when a high quality pro-sumer router in AP mode will segregate that traffic for you.

Removed extra guest net AP.

Kept secondary IoT AP to work as a switch and help carry the weight of the many IoT devices I have.

K.I.S.S.
