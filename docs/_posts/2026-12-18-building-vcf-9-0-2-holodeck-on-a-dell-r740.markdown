---
layout: post
title: "Building VMware Cloud Foundation 9.0.2 in My Homelab with HoloDeck"
date: 2026-12-18
published: true
categories: [Homelab, VMware, VCF]
tags: [holodeck, vcf, esxi, vsan, nsx, offline-depot, homelab]
description: "A hands-on deployment of a four-node nested VCF 9.0.2 management domain on a single Dell PowerEdge R740, including offline depot recovery and troubleshooting."
---

I have spent a lot of time working with VMware Tanzu, and my Dell PowerEdge R740 had been the foundation of my Tanzu homelab. This time I wanted to repurpose it and get hands-on with VMware Cloud Foundation (VCF) 9.0.2 through HoloDeck.

Could I deploy a functional VCF management domain with four nested ESXi hosts, vCenter, NSX, SDDC Manager and VCF Operations on a single physical server with 24 CPU cores, 384 GB of RAM and spinning disks?

The short answer is **yes**. The longer answer involves cleaning up my old NSX deployment, matching exact binary versions, building an offline software depot manually, tracking down a TLS error, and waiting nearly seven hours for the final deployment attempt to complete. This post documents that journey, including the detours that ended up teaching me the most.

> This is a nested learning environment, not a production sizing or support recommendation. I used software I was entitled to download. The old CPU, HDD-backed storage, permissive isolated trunk and HTTP depot are deliberate lab compromises. Never copy these settings blindly into production.

## 1. Hardware, deployment scope and architecture

| Component | My environment |
|---|---|
| Physical server | Dell PowerEdge R740 |
| CPU | 2 × Intel Xeon Gold 6126 (24 physical cores, 48 logical processors total) |
| Physical memory | 384 GiB |
| Physical hypervisor | ESXi 8.0 Update 3c, build 24414501 |
| Disk controller | Dell PERC H730P |
| Physical storage | Four 1 TB HDDs; VMFS-6 datastore1, approximately 3.86 TB usable |
| Physical ESXi | esx-1.deephackmode.io — 192.168.86.23 |
| Physical vCenter | vc-1.deephackmode.io |
| Home LAN | 192.168.86.0/24 |
| DNS, ESXi gateway and NTP | Raspberry Pi — 192.168.86.34 |
| HoloRouter | 192.168.86.251 |
| Offline depot | 192.168.86.252 |
| HoloDeck release | 9.0.2 (HoloRouter build 0424) |
| Nested VCF version | 9.0.2.0 |
| Site | A, CIDR 10.1.0.0/20, DNS domain vcf.lab |
| vSAN | Original Storage Architecture (OSA) |
| Scope | Management domain only, four nested hosts |

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/architecture.png" alt="Physical and nested architecture" title="Physical and nested architecture">
</div>
<figcaption>Figure 1 — One physical ESXi server runs HoloRouter, the depot, the installer and four nested ESXi VMs. The six management appliances run inside the nested cluster, not as additional peers on the physical host.</figcaption>
</figure>

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/01-idrac-disks.webp" alt="Physical disks in iDRAC" title="Physical disks in iDRAC">
</div>
<figcaption>Figure 2 — The existing HDD storage as reported by iDRAC.</figcaption>
</figure>

I explicitly chose a single-site management-only deployment. I left out a separate workload domain, NSX Edge cluster, Supervisor and VCF Automation deployment for now. The VCF Automation installation archive is nevertheless required by the offline depot validation.

The physical vCenter remains independent of the nested vCenter. HoloRouter is a VM on the parent environment, handling the lab networking and deployment automation. The isolated trunk carries nested networks without attaching them directly to my home LAN.

## 2. Clean up the previous Tanzu and NSX environment

Before adding anything new, I decommissioned the Tanzu deployment and reclaimed its resources. My original running VMs included Ops Manager, Router-VM-1, NSX Manager, two Edge nodes, physical vCenter and vCLS. I did not want the old NSX fabric competing for the resources or networks needed by HoloDeck.

On the physical ESXi host, I captured an inventory and baseline:

```bash
esxcli hardware cpu global get
esxcli hardware cpu list | grep "Brand" | sort -u
vim-cmd vmsvc/getallvms
esxcli vm process list
esxcli network ip interface ipv4 get
esxcli network vswitch standard list
esxcli network vswitch dvs vmware list
esxcli storage filesystem list
esxcli storage vmfs extent list
esxcli network ip dns server list
esxcli network ip route ipv4 list
esxtop -b -n 1 | cut -d ',' -f 1-40
```

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/02-memory-before-cleanup.png" alt="Memory usage before NSX cleanup" title="Memory usage before NSX cleanup">
</div>
<figcaption>Memory usage before NSX cleanup</figcaption>
</figure>

The old Ubuntu router used 192.168.50.1/24 on ens192 and 192.168.86.199/24 on ens224. Its former lab route was 192.168.16.0/24 via 192.168.50.13, with outbound masquerading on ens224. I checked that it wasn't the physical ESXi management gateway before retiring it:

```bash
hostname
ip -br addr
ip route
sudo ss -lntup
sudo iptables -t nat -L -n -v
```

### Removing NSX dependencies

My cleanup order was to retire the Tanzu workloads first, remove the old NSX segments and Tier-1/Tier-0 routing dependencies, remove the Edge cluster and Edge transport nodes, and finally remove NSX host preparation and the manager. These screenshots document the objects I worked through; the exact click sequence for every deletion was not retained.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/03-legacy-nsx-segments.webp" alt="Old NSX segments" title="Old NSX segments">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/04-legacy-tier1.webp" alt="Old Tier-1 gateways" title="Old Tier-1 gateways">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/05-legacy-tier0.webp" alt="Old Tier-0 gateway" title="Old Tier-0 gateway">
</div>
<figcaption>Legacy NSX configuration: segments, Tier-1 gateways and Tier-0 gateway</figcaption>
</figure>

**Issue #1: a Tier-0 interface could not be deleted.** NSX returned error 500030: the interface IP2-EdgeNode2 was referenced by the default Locale Service. This was an object dependency, not an ESXi connectivity problem. I removed the dependent configuration before attempting to delete the Tier-0 gateway again. The gateway was then successfully removed.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/06-legacy-edge-nodes.webp" alt="Existing Edge transport nodes" title="Existing Edge transport nodes">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/07-legacy-edge-cluster.webp" alt="Existing Edge cluster" title="Existing Edge cluster">
</div>
<figcaption>Existing Edge transport nodes and Edge cluster</figcaption>
</figure>

**Issue #2: Detach Transport Node Profile was greyed out.** The physical cluster used a vSphere Lifecycle Manager image. Rather than manually deleting NSX VIBs or tearing down a switch underneath it, I used NSX's host removal workflow. Before removing the distributed switch or manager, I verified both the physical vCenter and NSX Manager NICs were still on VM Network, not VDS-NSX.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/08-physical-cluster-image.webp" alt="Physical cluster lifecycle image" title="Physical cluster lifecycle image">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/09-detach-profile-disabled.webp" alt="Disabled detach action" title="Disabled detach action">
</div>
<figcaption>Lifecycle-managed physical cluster and disabled Detach Transport Node Profile action</figcaption>
</figure>

```bash
# IDs 1 and 5 were the physical vCenter and old NSX Manager in my inventory.
for id in 1 5; do
    echo "===== VM ID: $id ====="
    vim-cmd vmsvc/device.getdevices "$id" | \
        grep -E 'label = "Network adapter|summary =|deviceName =|macAddress ='
done
```

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/10-remove-nsx.webp" alt="Remove NSX confirmation" title="Remove NSX confirmation">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/11-nsx-host-removal.webp" alt="NSX host configuration after removal" title="NSX host configuration after removal">
</div>
<figcaption>Removing NSX host preparation and verifying the resulting host configuration</figcaption>
</figure>

I removed the unused VDS-NSX and the old NSX Manager after host cleanup. The earlier vmk10 and vmk50 interfaces disappeared; only vmk0 remained. The physical cluster retained its old name, ClusterNSX, even though NSX had been removed.

```bash
esxcli software vib list | grep -Ei 'nsx|vsipfwlib'
esxcli software component list | grep -i nsx
esxcli network vswitch dvs vmware list
esxcli network vswitch standard list
esxcli network ip interface ipv4 get
vim-cmd vmsvc/getallvms
esxcli storage filesystem list
```

The NSX and distributed-switch checks returned no entries. The remaining VM inventory contained vc-1 and the internal vCLS VM. The surviving vSwitch0 had vmnic0, VM Network and Management Network, MTU 1500. datastore1 had 3,685,112,348,672 bytes free (about 3.69 TB).

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/12-memory-after-cleanup.png" alt="Physical memory after cleanup" title="Physical memory after cleanup">
</div>
<figcaption>Physical memory after cleanup</figcaption>
</figure>

**Caution:** decommissioning an NSX environment is destructive. These steps are specific to a disposable lab; preserve any workloads, dependencies and backups you actually need, and confirm management connectivity before deleting network configuration.

### Verify connectivity, DNS and time

```bash
vmkping -I vmk0 -c 3 192.168.86.34
vmkping -I vmk0 -c 3 8.8.8.8
nslookup vmware.com
esxcli system ntp get
```

Both ping tests returned 0% loss, DNS resolution worked, and NTP was enabled with server 192.168.86.34 and synchronized time. This gave me a clean baseline.

## 3. Create the isolated HoloDeck trunk

I created a separate standard switch with no physical uplinks. VLAN 4095 is the virtual guest tagging trunk on a standard vSwitch; it lets the nested environment handle its own VLAN tags. I configured jumbo frames on this switch and relaxed the security policies **only on the HoloDeck port group** to allow the nested traffic.

On esx-1:

```bash
esxcli network vswitch standard add \
    --vswitch-name=vSwitch-Holodeck

esxcli network vswitch standard set \
    --vswitch-name=vSwitch-Holodeck --mtu=9000

esxcli network vswitch standard portgroup add \
    --portgroup-name=Holodeck-Trunk --vswitch-name=vSwitch-Holodeck

esxcli network vswitch standard portgroup set \
    --portgroup-name=Holodeck-Trunk --vlan-id=4095

esxcli network vswitch standard portgroup policy security set \
    --portgroup-name=Holodeck-Trunk \
    --allow-promiscuous=true \
    --allow-mac-change=true \
    --allow-forged-transmits=true

esxcli network vswitch standard list
esxcli network vswitch standard portgroup list
esxcli network vswitch standard portgroup policy security get \
    --portgroup-name=Holodeck-Trunk
```

My output confirmed:

| Setting | Value |
|---|---|
| vSwitch | vSwitch-Holodeck |
| Uplinks | None |
| MTU | 9000 |
| Port group | Holodeck-Trunk |
| VLAN ID | 4095 |
| Promiscuous mode | Accept |
| MAC address changes | Accept |
| Forged transmits | Accept |

The uplink-free switch is important: don't apply these policies to the physical management port group or expose the nested trunk to an untrusted network. The MTU setting alone is not proof of end-to-end jumbo frame connectivity.

## 4. Download the binaries — match the exact release

I started with the [HoloDeck 9.0.2 downloads page](https://vmware.github.io/Holodeck/9.0.2/downloads/) and my entitled account in the [Broadcom Support Portal](https://support.broadcom.com/). Initially the files were in C:\Holodeck\Binaries; I later moved the folder to D:\Holodeck.

| File | Purpose |
|---|---|
| holorouter-9.0.2.0424.ova | HoloRouter |
| vcf-offline-depot-appliance-0.1.3.ova | Offline depot (used later) |
| VCF-SDDC-Manager-Appliance-9.0.2.0.25151285.ova | Correct VCF Installer |
| VMware-VMvisor-Installer-9.0.2.0.25148076.x86_64.iso | Correct nested ESXi installer |

I originally downloaded SDDC Manager build 25602461 (9.0.2.0100), its upgrade tar, and ESXi build 25953133 (9.0.2.0200). They were newer patches, but not the versions requested by HoloDeck's 9.0.2.0 precheck. More on that shortly. The upgrade tar was not needed for the initial deployment.

## 5. Deploy HoloRouter

From my physical vCenter I deployed the HoloRouter OVA onto datastore1. I mapped the first NIC to VM Network and the second and third adapters to Holodeck-Trunk. The second site was not used in this deployment; the internal interfaces initially appeared down prior to lab configuration.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/13-holorouter-nics.webp" alt="HoloRouter VM hardware and port group mappings" title="HoloRouter VM hardware and port group mappings">
</div>
<figcaption>HoloRouter VM hardware and port group mappings</figcaption>
</figure>

I configured management networking as follows:

- IPv4: 192.168.86.251/24
- Gateway, DNS and NTP: 192.168.86.34
- DNS search domain: deephackmode.io

After the appliance came up, I SSH'd in and tested:

```bash
hostname
uptime
ip -br addr
ip route
resolvectl status
timedatectl
curl -k -I --connect-timeout 10 https://vc-1.deephackmode.io
curl -I --connect-timeout 10 https://support.broadcom.com
```

vCenter responded HTTP 200, HoloRouter time was synchronized and DNS pointed to the Raspberry Pi. The public Broadcom site returned HTTP 403 with a Cloudflare challenge; that response established that the request reached the web service, not that API/download access was granted.

The `-k` option is useful for a controlled diagnostic of a lab appliance with an untrusted certificate. It skips certificate verification, so it does not establish server identity.

### Copy the installation media

From Windows PowerShell (use the actual source directory after moving it):

```powershell
scp "D:\Holodeck\Binaries\VCF-SDDC-Manager-Appliance-9.0.2.0.25151285.ova" root@192.168.86.251:/holodeck-runtime/bin/9.0.2.0/
scp "D:\Holodeck\Binaries\VMware-VMvisor-Installer-9.0.2.0.25148076.x86_64.iso" root@192.168.86.251:/holodeck-runtime/bin/9.0.2.0/
```

On HoloRouter:

```bash
ls -lh /holodeck-runtime/bin/9.0.2.0/
```

If deploying a different HoloDeck/VCF release, use its own binary matrix. Do not rename an incompatible ISO or OVA just to satisfy the filename check.

## 6. Create a HoloDeck configuration

On HoloRouter, enter PowerShell. My appliance had PowerShell 7.4.3 and VMware PowerCLI 13.3.0.24145081.

```powershell
pwsh
$credential = Get-Credential -UserName 'administrator@vsphere.local' `
    -Message 'Physical vCenter credentials'

New-HoloDeckConfig `
    -Description "R740 VCF 9.0.2 Management Domain" `
    -TargetHost "vc-1.deephackmode.io" `
    -Username $credential.UserName `
    -Password $credential.GetNetworkCredential().Password

Get-HoloDeckConfig
```

The configuration ID was hi50:

```text
ConfigID    : hi50
Description : R740 VCF 9.0.2 Management Domain
ConfigPath  : /holodeck-runtime/config/hi50.json
```

HoloDeck also created a JSON state file under /holodeck-runtime/state. I powered down the lab for the night and resumed the same configuration the next day, rather than creating a second config.

```powershell
Get-HoloDeckConfig
Import-HoloDeckConfig -ConfigId hi50 | Out-Null
```

A fresh PowerShell process does not inherit the preceding session's config. Keep one configuration per deployment. Configuration, output and state can contain credentials; never publish their full contents.

### Keep the deployment running while disconnected

**Issue #3: tmux and screen on HoloRouter.** Installing/launching tmux on the Photon appliance resulted in `server exited unexpectedly`; screen was not available in its configured tdnf repos.

```bash
command -v tmux
command -v screen
tmux new -s holodeck
tdnf info screen
```

My Raspberry Pi runs Debian, so I installed tmux there instead. This is the session arrangement I used:

```bash
# On Windows:
ssh <pi-user>@192.168.86.34

# On the Raspberry Pi:
sudo apt install tmux
tmux new -s holodeck
ssh root@192.168.86.251
pwsh
Import-HoloDeckConfig -ConfigId hi50 | Out-Null
```

Detach with Ctrl-b, then d. Reconnect to the Pi and run `tmux attach -t holodeck`. The Pi must stay powered on and its SSH connection to HoloRouter must survive. This is not protection against an appliance/server reboot.

## 7. Start the single-site deployment

My first deployment used the online depot:

```powershell
New-HoloDeckInstance `
    -Version "9.0.2.0" `
    -InstanceID "holo" `
    -Site a `
    -CIDR "10.1.0.0/20" `
    -DNSDomain "vcf.lab" `
    -vSANMode OSA `
    -ManagementOnly `
    -DepotType Online `
    -LogLevel INFO
```

**Issue #4: exact binary mismatch.** My first precheck failed before provisioning:

```text
[ERROR] VCF Installer binary was not found.
Download ... VCF-SDDC-Manager-Appliance-9.0.2.0.25151285.ova
[ERROR] Failed to complete Pre-Checks.
```

I downloaded the exact two builds listed above and transferred them into the version-specific runtime directory. I left the newer patch files there, but did not rely on them for this run. The next precheck passed the binary stage.

**Issue #5: deprecated CPU and HDD storage.** The precheck identified my Intel first-generation Xeon Scalable (Skylake) CPU as deprecated for vSphere 9.0. HoloDeck can proceed on legacy CPUs but does not guarantee behavior. I accepted this risk for a disposable lab. It also identified the datastore's backing media as HDD and warned against degraded ESA performance. I chose OSA.

The capacity checks for CPU, memory and storage passed. HoloDeck found a single-site deployment feasible. I selected trunk port group option 1 (Holodeck-Trunk).

```text
[SUCCESS] CPU count ... compliant with the minimum requirement.
[SUCCESS] Total Memory ... compliant with the minimum requirement.
[SUCCESS] Storage capacity ... compliant with the minimum requirement.
[SUCCESS] Selected trunk port group: Holodeck-Trunk
[SUCCESS] NTP service is running ...
[INFO] Target host hardware supports Single site deployment
[SUCCESS] Pre-Checks are complete
```

Target Datacenter was Datacenter, Cluster was ClusterNSX, datastore was datastore1, and target host version was 8.0.3. These results establish that the lab met HoloDeck's precheck, not that the CPU or storage is certified for production VCF 9.

The automation created four ESXi VMs, a HoloDeckISO folder on datastore1, and configured HoloRouter's internal networks and DNS.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/14-four-nested-hosts.webp" alt="Four nested ESXi VMs in physical vCenter" title="Four nested ESXi VMs in physical vCenter">
</div>
<figcaption>Four nested ESXi VMs in physical vCenter</figcaption>
</figure>

At 23:37:47 UTC on December 17, the VCF Installer deployed successfully. The automation waited for VMware Tools, copied/refreshed the vSAN HCL file and updated the appliance settings. I was now ready to deploy the management domain — or so I thought.

## 8. Online depot failure: a different kind of token

At the prompt I entered what I thought was the required support-site token, chose no proxy, and continued. The installer eventually failed during depot configuration:

```text
[ERROR] Depot setup failed. HTTP 400
errorCode: VMWARE_DEPOT_INVALID_DOWNLOAD_TOKEN
message: Download token should be alphanumeric [A-Z][a-z][0-9]
         and should be less or equals to 32 characters.
referenceToken: QDNBF1
```

**Issue #6: the online download token was invalid.** The token I had entered clearly did not match the depot token format. I tried to locate Generate Download Token in the Broadcom portal but encountered:

```text
Access Denied
Please contact your administrator for access to this feature.
```

My account could manually download the required software. Rather than trying to work around account permissions, I switched to an offline depot using the entitled download files and corresponding release metadata. If you cannot legally access the necessary binaries and signed metadata, resolve entitlement issues with your organization or Broadcom first.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/15-broadcom-vcf-downloads.webp" alt="VCF 9.0.2.0 product groups in the Broadcom portal" title="VCF 9.0.2.0 product groups in the Broadcom portal">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/16-installer-and-metadata.webp" alt="Installer exact build and offline depot metadata archive" title="Installer exact build and offline depot metadata archive">
</div>
<figcaption>VCF 9.0.2.0 downloads: product groups, exact installer build and offline depot metadata</figcaption>
</figure>

## 9. Build an offline depot manually

The offline depot became one of the most useful parts of this exercise. It gave me a reproducible local copy of the binaries and avoided waiting on online downloads during bring-up.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/depot-flow.png" alt="Offline depot flow and HTTP/HTTPS recovery" title="Offline depot flow and HTTP/HTTPS recovery">
</div>
<figcaption>Figure 3 — Entitled downloads were copied to NGINX on the offline appliance. HoloRouter validated the files, but VCF Installer required a separate HTTP configuration fix.</figcaption>
</figure>

### Deploy the offline depot appliance

I used vcf-offline-depot-appliance-0.1.3.ova and named the VM VCF-Offline-Depot on the physical vCenter. I connected it to VM Network, configured hostname vcf-depot.deephackmode.io, address 192.168.86.252/24 and gateway 192.168.86.34. Skip automatic downloads when manually populating the depot. Allow the first-boot configuration and automatic reboot to finish before connecting.

```bash
ssh admin@192.168.86.252
hostname
ip -br addr
ip route
df -h
lsblk
sudo systemctl status nginx --no-pager
sudo ls -lah /var/www/build
```

My root filesystem was 327 GiB with 307 GiB available; NGINX was running and /var/www/build was empty. The /tmp mount was only about 985 MiB, so I staged the large files under the admin home directory, not /tmp.

### Download the release-specific files

From the VCF 9.0.2.0 download groups I obtained the following. The installer and ESXi ISO were already on HoloRouter, so I copied those rather than downloading them again.

| Component | Filename | Depot folder under PROD/COMP |
|---|---|---|
| ESXi | VMware-VMvisor-Installer-9.0.2.0.25148076.x86_64.iso | ESX_HOST |
| NSX | nsx-unified-appliance-9.0.2.0.25150388.ova | NSX_T_MANAGER |
| SDDC Manager | VCF-SDDC-Manager-Appliance-9.0.2.0.25151285.ova | SDDC_MANAGER_VCF |
| vCenter | VMware-VCSA-all-9.0.2.0.25148086.iso | VCENTER |
| Operations collector | Operations-Cloud-Proxy-9.0.2.0.25137840.ova | VCF_OPS_CLOUD_PROXY |
| Automation | vmsp-vcfa-combined-9.0.2.0.25145732.tar | VRA |
| Operations | Operations-Appliance-9.0.2.0.25137838.ova | VROPS |
| Fleet management | VCF-OPS-Lifecycle-Manager-Appliance-9.0.2.0.25137839.ova | VRSLCM |
| Metadata | vcf-9.0.2.0-offline-depot-metadata.zip | Extract at depot root |

The resulting staging directory was 56 GiB. I calculated SHA-256 hashes before transferring the binaries and again afterward.

```powershell
Get-ChildItem D:\Holodeck\OfflineDepot -File |
    Get-FileHash -Algorithm SHA256 |
    Format-List
```

The local and remote hashes for the transferred Windows files matched. The installer and ISO hashes were recorded as well; the installer and metadata hashes also match the values shown in my portal screenshot. Always compare against the vendor's published checksums when available. A matching transfer hash alone does not authenticate the initial download.

The exact recorded SHA-256 values are in the [checksum manifest](/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/depot-sha256.txt).

### Transfer and populate the depot

The following reproduces my staging layout (run from your Windows desktop):

```powershell
ssh admin@192.168.86.252 "mkdir -p ~/depot-staging"
Set-Location D:\Holodeck\OfflineDepot
Get-ChildItem -File | ForEach-Object {
    scp $_.FullName admin@192.168.86.252:depot-staging/
    if ($LASTEXITCODE -ne 0) { throw "SCP failed: $($_.Name)" }
}
```

From HoloRouter, copy the two base files too:

```bash
cd /holodeck-runtime/bin/9.0.2.0
scp VCF-SDDC-Manager-Appliance-9.0.2.0.25151285.ova \
    admin@192.168.86.252:depot-staging/
scp VMware-VMvisor-Installer-9.0.2.0.25148076.x86_64.iso \
    admin@192.168.86.252:depot-staging/
```

On the depot:

```bash
cd ~/depot-staging
ls -lh
du -sh .
sha256sum *
```

The metadata ZIP contains the PROD directory structure for the catalog, manifest, vSAN HCL and compatibility data. Extract it at /var/www/build, not /var/www/build/PROD (which would produce PROD/PROD).

```bash
sudo python3 -m zipfile -e vcf-9.0.2.0-offline-depot-metadata.zip /var/www/build

DEPOT=/var/www/build/PROD/COMP
sudo mkdir -p "$DEPOT"/{ESX_HOST,NSX_T_MANAGER,SDDC_MANAGER_VCF,VCENTER,VCF_OPS_CLOUD_PROXY,VRA,VROPS,VRSLCM}

sudo mv -v VMware-VMvisor-Installer-9.0.2.0.25148076.x86_64.iso "$DEPOT/ESX_HOST/"
sudo mv -v nsx-unified-appliance-9.0.2.0.25150388.ova "$DEPOT/NSX_T_MANAGER/"
sudo mv -v VCF-SDDC-Manager-Appliance-9.0.2.0.25151285.ova "$DEPOT/SDDC_MANAGER_VCF/"
sudo mv -v VMware-VCSA-all-9.0.2.0.25148086.iso "$DEPOT/VCENTER/"
sudo mv -v Operations-Cloud-Proxy-9.0.2.0.25137840.ova "$DEPOT/VCF_OPS_CLOUD_PROXY/"
sudo mv -v vmsp-vcfa-combined-9.0.2.0.25145732.tar "$DEPOT/VRA/"
sudo mv -v Operations-Appliance-9.0.2.0.25137838.ova "$DEPOT/VROPS/"
sudo mv -v VCF-OPS-Lifecycle-Manager-Appliance-9.0.2.0.25137839.ova "$DEPOT/VRSLCM/"
```

A multi-line console paste initially executed just the first move. I discovered this by listing the staging and target directories, then ran the remaining commands individually. Don't assume a pasted block finished successfully.

```bash
sudo chown -R nginx:nginx /var/www/build
sudo find /var/www/build -type d -exec chmod 750 {} \;
sudo find /var/www/build -type f -exec chmod 640 {} \;
sudo nginx -t
sudo systemctl reload nginx
sudo find /var/www/build -type f | sort
```

The final tree contained 14 files: eight installation binaries and six metadata files.

```text
PROD/
├── COMP/
│   ├── ESX_HOST/                          [ESXi ISO]
│   ├── NSX_T_MANAGER/                     [NSX OVA]
│   ├── SDDC_MANAGER_VCF/
│   │   ├── Compatibility/VmwareCompatibilityData.json
│   │   └── [SDDC Manager OVA]
│   ├── VCENTER/                           [vCenter ISO]
│   ├── VCF_OPS_CLOUD_PROXY/               [collector OVA]
│   ├── VRA/                               [Automation TAR]
│   ├── VROPS/                             [Operations OVA]
│   └── VRSLCM/                            [fleet management OVA]
├── metadata/
│   ├── manifest/v1/vcfManifest.json
│   └── productVersionCatalog/v1/
│       ├── productVersionCatalog.json
│       └── productVersionCatalog.sig
└── vsan/hcl/
    ├── all.json
    └── lastupdatedtime.json
```

### Validate the depot from HoloRouter

From the HoloRouter shell:

```bash
curl -I --connect-timeout 10 http://192.168.86.252/
curl -I --connect-timeout 10 http://192.168.86.252/PROD/metadata/manifest/v1/vcfManifest.json
curl -I --connect-timeout 10 http://192.168.86.252/PROD/COMP/VCENTER/VMware-VCSA-all-9.0.2.0.25148086.iso
```

All three returned HTTP 200. Then from PowerShell on HoloRouter:

```powershell
Test-OfflineDepotConfiguration `
    -Version "9.0.2.0" `
    -offline_depot_protocol "http" `
    -offline_depot_ip "192.168.86.252" `
    -offline_depot_port "80" `
    -timeout 30
```

The command verified the full set of file patterns and ended with:

```text
[SUCCESS] All required files and folders are present.
[SUCCESS] Offline depot configuration validation completed successfully.
```

It also printed `Failed to write to log file: Cannot bind argument to parameter 'Path' because it is an empty string.` after each message. This was a logging-context warning in my fresh PowerShell session, not a failed file check. I imported the existing configuration for the actual retry. HTTP 200 and the pattern checks establish reachability and structure, not full installer readiness — which I was about to learn.

## 10. Resume the same instance instead of rebuilding

I already had four nested ESXi hosts and the installer VM, so I did not want to start from scratch or create a new instance. Before retrying I backed up the deployment state on HoloRouter.

```bash
umask 077
BACKUP="/root/holodeck-backup-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP"
cp -a /holodeck-runtime/config "$BACKUP/"
cp -a /holodeck-runtime/state "$BACKUP/"
cp -a /holodeck-runtime/output "$BACKUP/"
du -sh "$BACKUP"
ls -lah "$BACKUP"
```

This created a 188 KiB backup at /root/holodeck-backup-20261218-030929. It is only a backup of the HoloDeck automation state, not of the VCF appliances or vSAN data. Treat it as secret material.

I examined the installed function before retrying:

```powershell
Get-Command New-HoloDeckInstance
(Get-Command New-HoloDeckInstance).Definition |
    Select-String -Pattern 'DepotType|LoadHolodeckInstance|InitializeHolodeckInstance|InProgress|retry' -Context 2,3
```

The implementation included a retry path for an in-progress instance and a separate offline depot configuration checkpoint. I reused the original configuration ID and instance ID and changed only the depot type.

```powershell
Import-HoloDeckConfig -ConfigId hi50 | Out-Null

New-HoloDeckInstance `
    -Version "9.0.2.0" `
    -InstanceID "holo" `
    -Site a `
    -CIDR "10.1.0.0/20" `
    -DNSDomain "vcf.lab" `
    -vSANMode OSA `
    -ManagementOnly `
    -DepotType Offline `
    -LogLevel INFO
```

At the offline depot prompts I supplied 192.168.86.252, port 80, protocol http; my local depot did not require authentication. The tool validated the offline depot, loaded holo, recognized the existing datastore ISO folder and went directly to the management domain stage. So far, so good.

## 11. Offline depot failure: HTTP is not HTTPS

**Issue #7: offline depot TLS negotiation failed.** At 03:16:01 UTC on December 18, I hit another issue:

```text
[INFO] Depot Type selected: offline
[ERROR] Depot setup failed. HTTP 403
errorCode: VMWARE_DEPOT_CONNECT_FAILURE
message: Secure protocol communication error, check logs for more details
referenceToken: H40HD0
```

This was confusing: the HoloRouter tests all passed. What was the installer doing differently?

### Find the installer and its login details

I retrieved the installer information from HoloRouter. The config is session-specific; import hi50 if necessary. Inspect it locally, not on a recorded/shared terminal. The network and appliance object commands may expose secrets; do not paste their output into a blog or support ticket.

```powershell
Get-HoloDeckConfig
Import-HoloDeckConfig -ConfigId hi50 | Out-Null

# Separate commands onto separate lines; don't concatenate assignments and pipelines.
$installer = $config.'holodeck-sddc'.'Site-A'.'vcf-installer'
# Inspect locally ONLY, if needed:
$installer | ConvertTo-Json -Depth 10
# The configured master password is also available locally in:
# $config.masterPassword
```

The installer was vcfinstaller-a.site-a.vcf.lab, 10.1.10.250/25. I connected using the vcf account. When that account could not sudo or su, the physical vSphere web console allowed me to log in as root. A one-line temporary sudoers entry can simplify a console that doesn't support paste, but remove it immediately once troubleshooting is over. Prefer root console access where practical; do not change SSH root login policy merely for convenience.

### Test from the actual failing appliance

```bash
hostname -f
whoami
id
ip -br addr
ip route get 192.168.86.252
curl -vI --connect-timeout 10 http://192.168.86.252/
curl -I --connect-timeout 10 http://192.168.86.252/PROD/metadata/manifest/v1/vcfManifest.json
```

Both tests again returned HTTP 200. The installer routed to 192.168.86.252 via 10.1.10.129 (HoloRouter). Basic reachability was not the issue.

The readable LCM logs made the problem obvious:

```bash
grep -iE 'TlsFatalAlert|SSLHandshake|Secure protocol|DepotConnectionFailure|192\.168\.86\.252|H40HD0' \
    /var/log/vmware/vcf/lcm/lcm-debug.log | tail -n 60
```

The relevant lines (credentials omitted) were:

```text
Downloading ... productVersionCatalog.json from host 192.168.86.252 port 80
Getting file size ... URL[https://192.168.86.252:80/PROD/metadata/productVersionCatalog/v1/productVersionCatalog.json]
Recoverable I/O exception (org.bouncycastle.tls.TlsFatalAlert)
Got TlsFatalAlert connecting to 192.168.86.252:80
```

There it was: **VCF Installer was making an HTTPS request against my plain-HTTP NGINX port 80.** The returned 403 was an application-level depot connectivity error. It did not mean the NGINX server itself was refusing my requests.

### Allow HTTP for this isolated lab

William Lam documented [the VCF 9.0 installer HTTP offline-depot setting](https://williamlam.com/2025/06/using-http-with-vcf-9-0-installer-for-offline-depot.html), which matched my exact log evidence.

On the installer as root:

```bash
CONF=/opt/vmware/vcf/lcm/lcm-app/conf/application-prod.properties
ls -l "$CONF"
grep -n 'lcm.depot.adapter.httpsEnabled' "$CONF"
```

The vcf account could not read this file (mode 400, owner vcf_lcm). As root, grep returned no matching setting. I backed up the properties file and added the missing setting, then restarted LCM.

```bash
cp -a "$CONF" "$CONF.bak-$(date +%Y%m%d-%H%M%S)"
# Only append when absent; if present, edit the existing key instead.
printf '\nlcm.depot.adapter.httpsEnabled=false\n' >> "$CONF"
grep -n '^lcm.depot.adapter.httpsEnabled=' "$CONF"
systemctl restart lcm
systemctl status lcm --no-pager
```

Wait for the installer service to become ready. If you temporarily gave vcf sudo access via a dedicated sudoers file, remove that specific file as root and run `visudo -c`.

> Security caveat: HTTP does not encrypt or authenticate traffic. This adjustment is a lab-specific workaround on a trusted network; use HTTPS with a valid trusted certificate for production. Do not indiscriminately disable TLS or security features. Preserve the backup and restore the original setting when migrating to HTTPS.

At 03:38:24 UTC I reran the exact **Offline** command from section 10. The logs explicitly showed a retry using the same output file and loading instance holo; the existing nested hosts and installer were reused.

## 12. The deployment finally completes

I let the deployment run in my tmux-backed session. The final successful run took approximately 6 hours and 46 minutes, from 03:38 to 10:24 UTC on December 18 (10:38 PM December 17 to 5:24 AM EST December 18). That is the measured final attempt, not a benchmark or total hands-on time. The HDD datastore and nested environment are constraints; I did not measure exactly how much delay each caused.

The final logs included successful vCLS retreat mode, connectivity to the nested vCenter, and SDDC Manager configuration. HoloDeck restarted SDDC Manager services and discovered VCF Operations:

```text
10:21:38 [SUCCESS] Enabled vCLS Retreat Mode successfully
10:21:41 [SUCCESS] Connected to vCenter
10:24:08 [INFO] SDDC Manager configuration set successfully
10:24:09 [SUCCESS] Discovered VCF Operations Node: ops-a.site-a.vcf.lab
10:24:30 [INFO] Received SDDC Manager API Token
10:24:30 [ERROR] Response status code does not indicate success: 502 (Bad Gateway).
10:24:30 [SUCCESS] HoloDeck deployment completed successfully
```

**Issue #8: a 502 during final synchronization.** Because the SDDC Manager services had just been restarted, my hypothesis was that one backend was still coming online. I did not redeploy the management domain. Later, once the services had settled, I verified the status and repeated the sync.

```powershell
Get-HoloDeckInstance -InstanceID holo
Sync-HoloDeckInstance -Site a -InstanceID holo
```

```text
InstanceID : holo
Status     : Completed
ConfigID   : hi50
FilePath   : /holodeck-runtime/output/holo.json
```

At 12:21:22 UTC the second sync succeeded:

```text
[SUCCESS] Discovered VCF Operations Node: ops-a.site-a.vcf.lab
[INFO] Received SDDC Manager API Token
[INFO] Management Domain: mgmt-a already exists in Holodeck Instance
[SUCCESS] Successfully synced VCF Components with Holodeck Instance
```

That resolved the observed sync failure. It was not necessary to rebuild the instance. I also inspected the state JSON; my initial top-level Status table returned blank values, so I relied on Completed, the successful sync and the live management UIs rather than pretending every state entry had independently passed.

## 13. Access the nested management interfaces from Windows

At this stage I could use HoloRouter's browser environment (Webtop, if enabled) or directly access the management interfaces from my Windows desktop. I wanted the latter.

The nested Site A network is 10.1.0.0/20. The home LAN is 192.168.86.0/24. DNS resolution and IP routing are two separate things: resolving a nested FQDN won't make the destination reachable, and a static route won't make the name resolve.

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/access-path.png" alt="Desktop routing and split DNS" title="Desktop routing and split DNS">
</div>
<figcaption>Figure 4 — Windows sends queries for .vcf.lab to HoloRouter; traffic uses a route to the internal lab. The Raspberry Pi keeps its normal DNS/routing functions.</figcaption>
</figure>

### Add a route

I added the following on the Raspberry Pi, which I use for DNS and homelab routing:

```bash
sudo route add -net 10.1.0.0/20 gw 192.168.86.251
route -n
```

The route was present via eth0. On Windows I then confirmed TCP connectivity from 192.168.86.246:

```powershell
Test-NetConnection 10.1.10.250 -Port 443
```

```text
RemoteAddress    : 10.1.10.250
RemotePort       : 443
SourceAddress    : 192.168.86.246
TcpTestSucceeded : True
```

The successful test is definitive for reachability at that moment. My logs don't establish precisely which next hop Windows used. If your Windows default gateway isn't the Pi or another router that already knows the route, the Pi's routing table alone won't distribute that route to Windows. Check from an elevated Windows PowerShell:

```powershell
route print -4
Find-NetRoute -RemoteIPAddress 10.1.10.250
# If there is no correct route, add a persistent, direct route:
# route -p add 10.1.0.0 mask 255.255.240.0 192.168.86.251
```

The Linux route added with route add is runtime-only; persist it using your Pi's actual network manager if needed. If you have overlapping VPN or LAN routes, resolve those first. No public port forwarding is required.

### Configure split DNS with Windows NRPT

I tested HoloRouter as a DNS server before making changes:

```powershell
Resolve-DnsName vc-mgmt-a.site-a.vcf.lab -Server 192.168.86.251
Resolve-DnsName sddcmanager-a.site-a.vcf.lab -Server 192.168.86.251
Resolve-DnsName nsx-mgmt-a.site-a.vcf.lab -Server 192.168.86.251
Resolve-DnsName ops-a.site-a.vcf.lab -Server 192.168.86.251
```

All returned the expected addresses. Rather than replacing my usual DNS server, I added a Name Resolution Policy Table rule so that the lab namespace uses HoloRouter.

```powershell
# Elevated PowerShell
Add-DnsClientNrptRule -Namespace ".vcf.lab" `
    -NameServers "192.168.86.251" -Comment "HoloDeck DNS"
Clear-DnsClientCache
Resolve-DnsName vc-mgmt-a.site-a.vcf.lab
Get-DnsClientNrptRule
```

Ordinary resolution now returned 10.1.1.10 without a manually specified DNS server. Browser DNS-over-HTTPS or VPN policies can change resolution behavior, so check them if the browser does not match PowerShell results.

### Management endpoints

| Service | IP address | URL |
|---|---|---|
| Nested vCenter | 10.1.1.10 | [https://vc-mgmt-a.site-a.vcf.lab/ui](https://vc-mgmt-a.site-a.vcf.lab/ui) |
| SDDC Manager | 10.1.1.5 | [https://sddcmanager-a.site-a.vcf.lab](https://sddcmanager-a.site-a.vcf.lab) |
| NSX Manager | 10.1.1.20 | [https://nsx-mgmt-a.site-a.vcf.lab](https://nsx-mgmt-a.site-a.vcf.lab) |
| VCF Operations | 10.1.1.30 | [https://ops-a.site-a.vcf.lab](https://ops-a.site-a.vcf.lab) |
| VCF Installer | 10.1.10.250 | [https://vcfinstaller-a.site-a.vcf.lab](https://vcfinstaller-a.site-a.vcf.lab) |

All five interfaces were successfully accessed from my Windows desktop. Use the generated appliance-specific credentials; I have intentionally omitted passwords and tokens. The URLs are private to my lab. Browser certificate warnings are visible in my screenshots; I still need to establish proper certificate trust.

## 14. Validate the resulting environment

### Nested vCenter

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/18-nested-vcenter.webp" alt="Nested vCenter management cluster" title="Nested vCenter management cluster">
</div>
<figcaption>Nested vCenter management cluster</figcaption>
</figure>

The nested vCenter showed release 9.0.2.0 build 25148086, one datacenter, one cluster, four hosts and six management VMs: nsx-mgmt-01a, ops-a, opscollector-01a, opslcm-a, sddcmanager-a and vc-mgmt-a.

| Nested vCenter capacity snapshot | Used | Total |
|---|---:|---:|
| CPU | 18.81 GHz | 124.51 GHz |
| Memory | 171.97 GB | 383.98 GB |
| Storage | 435.44 GB | 3.52 TB |

These are **nested logical capacities**, not additional physical resources. The nested cluster also reported a vSAN performance service alarm and license warnings. I have not yet diagnosed the performance service alarm.

### NSX Manager

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/19-nested-nsx.webp" alt="NSX transport nodes prepared" title="NSX transport nodes prepared">
</div>
<figcaption>NSX transport nodes prepared</figcaption>
</figure>

All four hosts (10.1.1.101–104) showed NSX configuration Success, node status Up and the cluster Prepared. The tunnels column showed Not Available; this confirms host preparation, not verified overlay or north-south connectivity.

### SDDC Manager

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/20-sddc-manager.webp" alt="SDDC Manager guided setup" title="SDDC Manager guided setup">
</div>
<figcaption>SDDC Manager guided setup</figcaption>
</figure>

The UI welcomed me to the deployed VCF environment. Fleet management and vSphere Lifecycle Manager image tasks were successful. The screenshot also showed the default backup warning and the notice that the SDDC Manager UI is being phased out in favor of VCF Operations for Day-N workflows.

### VCF Operations

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/21-vcf-operations.webp" alt="VCF Operations dashboard" title="VCF Operations dashboard">
</div>
<figcaption>VCF Operations dashboard</figcaption>
</figure>

The dashboard discovered one VCF account/domain, one datacenter, one cluster, four hosts and six VMs. It also reported a finding and configuration drift that require follow-up. The evaluation banner showed an expiry of March 18, 2027. I am not treating the deployment as licensed for indefinite use.

### VCF Installer

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/22-vcf-installer.webp" alt="Installer previous deployment completed successfully" title="Installer previous deployment completed successfully">
</div>
<figcaption>Installer previous deployment completed successfully</figcaption>
</figure>

The installer reported the previous deployment completed successfully. Curiously, it displayed an online depot connection banner even though the successful run selected Offline. I would verify the actual configured depot endpoint before future lifecycle operations rather than infer the active configuration from that banner alone.

### Physical resource usage

Back on esx-1:

```bash
esxcli vm process list
esxcli storage filesystem list
esxtop
# In interactive esxtop, press m for memory.
```

<figure>
<div class="image-row-big">
<img class="popup-img" src="/assets/images/2026-12-18-building-vcf-9-0-2-holodeck-on-a-dell-r740/17-physical-memory-completed.png" alt="Physical ESXi memory usage after deployment" title="Physical ESXi memory usage after deployment">
</div>
<figcaption>Physical ESXi memory usage after deployment</figcaption>
</figure>

At the time of the snapshot:

| Metric | Physical host |
|---|---:|
| Physical memory total | 391,806 MB |
| Free memory | 175,131 MB (~171 GiB) |
| Memory overcommit average | 0.09 |
| Swap current | 0 MB |
| Balloon current | 0 MB |
| Memory state | High |
| Physical VM inventory | 9 running VMs (including vCLS) |
| datastore1 total | 3.86 TB (decimal) |
| datastore1 free | 2.32 TB (~60% free) |

The physical VM list showed vc-1, HoloRouter, the four nested ESXi VMs, holo-vcfinstaller-a, VCF-Offline-Depot and an internal vCLS VM. Each nested ESXi VM had roughly 96 GiB configured, but the physical memory granted was far lower at this idle snapshot. That memory headroom is not a guarantee under load; the two virtualization layers introduce overhead and potential contention. I would measure CPU ready, memory pressure, storage latency and vSAN health before adding workloads.

## 15. Troubleshooting summary

| Symptom | Cause / evidence | Resolution |
|---|---|---|
| Tier-0 interface error 500030 | Dependent locale service | Remove references before deleting Tier-0 |
| Detach profile disabled | NSX host preparation still present; lifecycle-managed cluster | Use NSX removal workflow, verify no NSX VIBs or VDS remain |
| tmux exits; screen unavailable | Appliance terminal/package issue | tmux on Raspberry Pi, SSH from inside tmux |
| Precheck cannot find VCF Installer | 9.0.2 patch builds didn't match 9.0.2.0 | Download exact OVA and ISO; rerun |
| CPU deprecation / HDD warning | Skylake, PERC-backed spinning media | Accept lab risk, management-only, choose OSA |
| HTTP 400 invalid download token | Incorrect token format; token generation denied | Use entitled manual offline depot files |
| Depot test log Path empty | Fresh PowerShell logging context | Validation passed; import current config for retry |
| HTTP 403 depot connect failure | LCM requested HTTPS on the HTTP listener | Confirm from installer log, set HTTP property, restart LCM, retry |
| Final sync HTTP 502 | Likely transient backend readiness after restart | Check Completed; rerun Sync-HoloDeckInstance later |
| Desktop cannot resolve lab names | Separate routing and DNS requirements | Route via HoloRouter, NRPT for .vcf.lab |

## 16. What I would do next

The management domain is deployed and reachable. It isn't yet a fully hardened or production-ready private cloud. My Day-2 checklist is:

- [ ] Rotate any credentials exposed during troubleshooting and ensure config/state/output backups remain protected.
- [ ] Remove any temporary sudo rules created to troubleshoot the installer, if still present.
- [ ] Establish persistent lab routing and optional conditional DNS forwarding on the Raspberry Pi.
- [ ] Configure trusted TLS certificates; consider moving the local depot to HTTPS.
- [ ] Configure external SFTP backups for SDDC Manager and NSX, plus vCenter file-based backup; test restores.
- [ ] Check vSAN health/performance service, physical disk latency, host alarms and Operations findings/configuration drift.
- [ ] Verify legal licensing/evaluation status and the actual depot connection.
- [ ] Establish a documented graceful shutdown and startup workflow before powering off the R740 again.
- [ ] Plan capacity before experimenting with NSX Edge, Supervisor, VCF Automation or a workload domain.

The biggest takeaway is that HoloDeck makes deploying a complex VCF stack approachable, but the best troubleshooting happened when I stopped relying on high-level errors and tested the underlying service from the appliance that actually failed. The two depot problems were particularly instructive: access to files does not imply possession of a valid download token, and a successful HTTP test does not establish that an application is using HTTP.

My old R740, despite its legacy CPU and HDDs, now runs a nested four-host VCF 9.0.2 management domain. I have a working environment where I can explore VCF Operations and the rest of the platform without needing four physical servers.

## References

- [HoloDeck 9.0.2 — Getting Started](https://vmware.github.io/Holodeck/9.0.2/)
- [HoloDeck 9.0.2 — Downloads](https://vmware.github.io/Holodeck/9.0.2/downloads/)
- [HoloDeck 9.0.2 — Offline Depot](https://vmware.github.io/Holodeck/9.0.2/offline_depot/)
- [HoloDeck release notes](https://github.com/vmware/Holodeck/blob/main/docs/release_notes.md)
- [William Lam — Using HTTP with VCF 9.0 Installer and SDDC Manager for Offline Depot](https://williamlam.com/2025/06/using-http-with-vcf-9-0-installer-for-offline-depot.html)
- [Broadcom CPU compatibility reference (KB 318697)](https://knowledge.broadcom.com/external/article/318697)
