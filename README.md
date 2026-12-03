## Phase 1 - Proxmox VE Installation & Initial Setup
My initial home lab setup from bare-metal hardware to deploying my first network service.
First of all, I bought a used PC from a friend to serve as the foundation for my home lab and checked its specifications. I also added an extra used RAM stick, and I plan on upgrading to a larger SSD in the near future.

**Starting Hardware Specs:**
* **CPU:** AMD Ryzen 3 2200G
* **RAM:** 16GB DDR4
* **Storage:** 240GB SSD
* **Network:** TP-Link Deco Mesh

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/51649c1f-7286-4706-8d6c-7d298a626389" />

(I added another 8gb RAM stick after taking this photo)
## 1. BIOS Configuration
Before installing anything, I entered the BIOS and enabled hardware virtualization, which is required to run virtual machines since I intend to use this host as a hypervisor.

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/e4ef7472-d74a-4f4a-add1-90f0c1ab01a6" />


## 2. Creating the Bootable USB
Next, I downloaded the **Proxmox VE ISO** installer along with **balenaEtcher**.

<img width="1334" height="211" alt="image" src="https://github.com/user-attachments/assets/ca120cad-45ec-4116-bbbb-30f6b9b81a46" />

<img width="699" height="48" alt="image" src="https://github.com/user-attachments/assets/10667ff6-fa08-41a5-a311-b6745f152c12" />


I then flashed the Proxmox ISO image onto a USB drive.

<img width="797" height="508" alt="image" src="https://github.com/user-attachments/assets/aa9acd07-0b63-45ae-9e53-a181b01f4c48" />


## 3. Installing Proxmox VE
I connected the server directly to my TP-Link Deco via Ethernet so it could pull an IP address automatically, plugged in the bootable USB, and booted into the Proxmox installer.

<img width="2880" height="2160" alt="image" src="https://github.com/user-attachments/assets/24243bf1-2865-4c9a-863a-390e7140ccd3" />


During the setup wizard, I set the `root` password and configured the static network settings. Once the installation finished, Proxmox rebooted and became accessible via its web interface.

<img width="1909" height="739" alt="image" src="https://github.com/user-attachments/assets/0e203aec-b443-45ed-833e-713c3729a0ba" />


## 4. Network & System Hardening
* **IP Reservation:** I opened the TP-Link Deco app and reserved the IP for the Proxmox host so DHCP would never assign it to another device.
* **Repositories & Updates:** Switched from the Enterprise repository to the **No-Subscription** repository and updated the system packages.

<img width="592" height="362" alt="image" src="https://github.com/user-attachments/assets/b2686db3-aa22-4c0a-9f66-39b9f381689b" />

## Phase 2 - Hosting My First Service (Pi-hole)
For my first self-hosted service, I decided to deploy **Pi-hole** for network-wide ad and tracker blocking, also let's be honest no one likes ads and it is a lightweight high-impact first project.
## 1. Creating the LXC Container
Instead of spinning up a full virtual machine, I deployed Pi-hole inside an unprivileged **LXC container** to keep resource usage minimal. First, I downloaded the **Debian 13** container template in Proxmox.

<img width="1444" height="60" alt="image" src="https://github.com/user-attachments/assets/c083a4c3-5b0c-499e-80a9-3c44e08e17ee" />


Next, I created the container (`CT 100`) with the following resource allocation:
* **OS Template:** Debian 13 (standard)
* **CPU / RAM:** 1 Core / 512MB RAM (512MB Swap)
* **Disk:** 4GB

<img width="756" height="568" alt="image" src="https://github.com/user-attachments/assets/734d55ea-1da7-4518-8529-f99ef38f3e74" />

<img width="385" height="138" alt="image" src="https://github.com/user-attachments/assets/82528b2d-8410-416f-b02e-f071c2ab50fb" />

<img width="307" height="60" alt="image" src="https://github.com/user-attachments/assets/a7772b04-b10c-4415-9c69-f051bf72ca2b" />

<img width="373" height="36" alt="image" src="https://github.com/user-attachments/assets/2f054c9c-dba4-49d7-8a6d-877da2eae2f0" />

<img width="378" height="73" alt="image" src="https://github.com/user-attachments/assets/98f0fa75-4d3f-4ec7-9ecd-d683cc92d146" />

<img width="755" height="255" alt="image" src="https://github.com/user-attachments/assets/4a81f65c-8063-4ca8-82d0-abe6b72ba4ff" />

<img width="370" height="64" alt="image" src="https://github.com/user-attachments/assets/17894269-16d2-4870-b719-b5a47248b08c" />


## 2. Installing Pi-hole
Once the container was running, I logged into the console as `root` using the password set during configuration.

<img width="267" height="75" alt="image" src="https://github.com/user-attachments/assets/1f1294a4-77b3-45bd-83d1-2754efee178d" />


I updated the container's packages and installed `curl`:
```bash
apt update && apt upgrade -y && apt install -y curl
```

<img width="1020" height="290" alt="image" src="https://github.com/user-attachments/assets/a50b3ac4-98ed-42a5-8c64-8453b0ff7483" />


Then I ran the official Pi-hole automated installer:
```bash
curl -sSL https://install.pi-hole.net | bash
```

<img width="1426" height="645" alt="image" src="https://github.com/user-attachments/assets/8184f46b-6e33-4c6e-b99f-cfb691fa611b" />


During the installation wizard, I configured the following options:
* **Upstream DNS Provider:** Cloudflare (`1.1.1.1`)

<img width="559" height="362" alt="image" src="https://github.com/user-attachments/assets/6adea27e-f342-4c4f-9662-3351d44ea76b" />


* **Query Logging:** Enabled

<img width="559" height="361" alt="image" src="https://github.com/user-attachments/assets/077b751c-b711-4cd1-88d5-a364c9cd3e7e" />


* **Privacy Mode:** `0 - Show everything` 

<img width="559" height="360" alt="image" src="https://github.com/user-attachments/assets/db32376b-2b95-40d2-9e71-6ceb76b698e0" />


Once complete, I accessed the web admin panel and logged in.

<img width="559" height="360" alt="image" src="https://github.com/user-attachments/assets/127a9297-80e0-407f-bf2e-963e0a70bc92" />


## 3. Router DNS Configuration & Automation
At this stage, the Pi-hole dashboard was live, but network devices were not yet routing DNS requests through it.

<img width="1247" height="946" alt="image" src="https://github.com/user-attachments/assets/4bdca124-dfe8-419a-b3b0-baa2dfa5ebcd" />


To route network traffic through Pi-hole, I updated the DHCP settings in the **TP-Link Deco** app:
- _**Primary DNS:** Pi-hole static IP_
- _**Secondary DNS:** `1.1.1.1`_
Also I reserved the IP for Pi-hole.
<img width="561" height="342" alt="image" src="https://github.com/user-attachments/assets/73348164-e445-483c-bd1c-6ed5a5b2d865" />

<img width="925" height="647" alt="image" src="https://github.com/user-attachments/assets/a886bbb4-2756-405a-bfd7-cf619c3b8aa0" />


After reconnecting devices to the Wi-Fi, the dashboard immediately came to life and started blocking ad and tracking queries.

<img width="1247" height="948" alt="image" src="https://github.com/user-attachments/assets/fffd932f-c4e4-4ef4-b695-bfe5b83994a7" />


Finally, I enabled **Start at boot** in Proxmox so Pi-hole automatically starts whenever the host reboots.

<img width="299" height="122" alt="image" src="https://github.com/user-attachments/assets/96d34636-354d-4a46-bcb6-98cc9a15269a" />

## Ending Notes
This marks the beginning of my home lab, which I plan on expanding in the near future. I really enjoyed every part of this project from searching for hardware to researching Proxmox and Pi-hole. Thankfully, I didn't run into any major issues along the way, and everything went smoothly as planned. This is the first of many home lab projects to come.

### Tools & Resources
* [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview)  Type-1 open-source virtualization platform
* [Pi-hole](https://pi-hole.net/)  Network-wide ad and tracker blocker
* [balenaEtcher](https://etcher.balena.io/)  Bootable USB image flasher
