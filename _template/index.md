# TITLE

<!--
Copy this file to docs/CATEGORY/LAB.md, replace the placeholders (TITLE,
CATEGORY/LAB, SLUG, node names...), and remove the comments and the optional
sections you don't need. The sample text and tables describe the template
topology (_template/topology.yml): two switches (S1, S2) running OSPF and
IBGP, with a Linux host attached to each.

Optional author byline (only for labs written by other contributors):

By [Author Name](https://github.com/author)
{.author-byline }
-->

Introductory paragraph: what is the problem, and why should the reader care? The first paragraph is also used as the page description in llms.txt, so make it a self-contained summary of the lab exercise.

In this lab exercise, you'll ...

![Lab topology](topology-SLUG.png)

<!-- Use the following admonition for unfinished labs (in the "Upcoming" nav section)

!!! Tip
    This lab is still under development. Follow [blog.ipspace.net](https://blog.ipspace.net/) or [Ivan Pepelnjak on LinkedIn](https://www.linkedin.com/in/ivanpepelnjak/) to find out when it will be ready.
-->

### Device Requirements {#req}

You can use any device supported by the _netlab_ [OSPF](https://netlab.tools/module/ospf/#platform-support), [BGP](https://netlab.tools/module/bgp/#platform-support), and [VLAN](https://netlab.tools/module/vlan/#platform-support) configuration modules. The device should support VXLAN and EVPN.

<!-- Alternatives and additions:

* You can use any device supported by the _netlab_ [VXLAN](https://netlab.tools/module/vxlan/#platform-support) and [EVPN](https://netlab.tools/module/evpn/#platform-support) configuration modules (netlab preconfigures VXLAN and EVPN; you'll build on that).
* The device should support EVPN IP-VRF instances (symmetric IRB) and anycast gateways ([VRF](https://netlab.tools/module/vrf/#platform-support) and [gateway](https://netlab.tools/module/gateway/#platform-support) modules).
* Use a device supported by the _netlab_ EVPN configuration module for the external switch(es) (default: FRRouting).
* The hosts (H1 and H2) are Linux virtual machines or containers.
* You can use the **netlab validate** command when running Arista EOS or FRRouting on the lab switches.
-->

## Start the Lab

Assuming you already [set up your lab infrastructure](../1-setup.md) or started a [GitHub codespace](../4-codespaces.md):

* Change directory to `CATEGORY/LAB`
* Execute **netlab up**
* Log into lab devices with **netlab connect** and verify that the IP addresses and the OSPF and BGP routing protocols are properly configured.

<!-- Use this text for labs with a minimal.yml topology (see services/1-pvlan)

The default lab topology (`topology.yml`) configures ... Start a simplified lab with **netlab up minimal.yml** if _netlab_ cannot configure VXLAN or EVPN on the device you want to use (you'll have to configure VXLAN and EVPN yourself).
-->

## Existing Device Configuration

* The switches in your lab (S1 and S2) are preconfigured with a *tenant* VLAN with VLAN tag 100.
* IPv4 addresses are configured on Linux hosts, switch loopback interfaces, and the interswitch link ([details](#addr)).
* The switches run OSPF in area 0 across the interswitch link ([details](#ospf)).
* The switches have an IBGP session between their loopback interfaces ([details](#bgp)).

<!-- Optional: establish the baseline (show the behavior before the student
changes the configuration; see evpn/8-proxy-arp)

## Establishing the Baseline

Sample printout (Arista EOS)
{ .code-caption }
```
s1#show bgp evpn
```
-->

## Configuration Tasks

Describe the configuration tasks, using generic terms (VTEP, MAC-VRF, route targets) when the configuration differs between devices, and list the platform-specific details (Arista EOS, FRRouting, Nexus OS...) after the generic description. Use **Configuration Guidelines** as the section title for labs in which the student has to figure out the details.

!!! Tip
    Add hints and links to other lab exercises, for example: you'll find the detailed VXLAN configuration instructions in the [Extend a Single VLAN Segment with VXLAN](../vxlan/1-single.md) lab exercise.

## Verification

<!-- Use this paragraph and the screenshot for labs with validation tests -->

You can use the **netlab validate** command if you're using Arista EOS or FRRouting on the lab switches. This is the printout you should get after completing the lab exercise:

![Validation results](validate-SLUG.png)

Alternatively, try to ping H2 from H1:

```
$ netlab connect h1 ping -c 3 h2
```

Inspect the EVPN routes on the switches with a command similar to **show bgp evpn**. This is the printout you should get on Arista EOS:

```
s1#show bgp evpn
```

**Next:** Let's do a [slightly more complex scenario](N-slug.md).

<!-- Optional: troubleshooting steps (referenced from later labs as LAB.md#tshoot)

## Troubleshooting {#tshoot}

!!! note
    The troubleshooting instructions use Arista EOS **show** commands and corresponding printouts. You'll need to find matching commands if you use a different platform.
-->

<!-- Optional: background information, packet-flow diagrams, or a recap

## Behind the Scenes {#bds}

![Packet flow](packet-flow-SLUG.png)
-->

## Cheating

* Shut down your lab with the **netlab down** command
* Start the lab from the `solution.yml` topology with the **netlab up solution.yml** command
* Explore the S1/S2 device configuration

<!-- Alternative for labs with custom configuration templates instead of solution.yml:

If you're using Arista EOS, you can use `netlab config -l s1,s2 TEMPLATE` to configure ... on S1 and S2.
-->

## Reference Information

<!--
Create the tables with the 'netlab report' command after 'netlab create':

netlab report wiring.md            # Lab Wiring
netlab report addressing.md        # Lab Addressing
netlab report ospf-areas.md        # OSPF Routing
netlab report bgp-neighbor.md      # BGP Routing

Run 'netlab show reports' to get the list of available reports.
-->

### Lab Wiring {#wiring}

| Origin Device | Origin Port | Destination Device | Destination Port |
|---------------|-------------|--------------------|------------------|
| s1 | Ethernet1 | s2 | Ethernet1 |
| h1 | eth1 | s1 | Ethernet2 |
| h2 | eth1 | s2 | Ethernet2 |

**Note:** The interface names depend on the devices you use in the lab. The printout was generated with Arista EOS running on S1 and S2.

### Lab Addressing {#addr}

| Node/Interface | IPv4 Address | IPv6 Address | Description |
|----------------|-------------:|-------------:|-------------|
| **s1** |  10.0.0.1/32 |  | Loopback |
| Ethernet1 | 10.1.0.1/30 |  | s1 -> s2 |
| Ethernet2 |  |  | [Access VLAN tenant] s1 -> h1 |
| Vlan100 |  |  | VLAN tenant (100) -> [h1,h2,s2] |
| **s2** |  10.0.0.2/32 |  | Loopback |
| Ethernet1 | 10.1.0.2/30 |  | s2 -> s1 |
| Ethernet2 |  |  | [Access VLAN tenant] s2 -> h2 |
| Vlan100 |  |  | VLAN tenant (100) -> [h1,s1,h2] |
| **h1** |
| eth1 | 172.16.0.3/24 |  | h1 -> [s1,h2,s2] |
| **h2** |
| eth1 | 172.16.0.4/24 |  | h2 -> [h1,s1,s2] |

### OSPF Routing (Area 0) {#ospf}

| Router | Interface | IPv4 Address | Neighbor(s) |
|--------|-----------|-------------:|-------------|
| s1 | Loopback | 10.0.0.1/32 | |
|  | Ethernet1 | 10.1.0.1/30 | s2 |
| s2 | Loopback | 10.0.0.2/32 | |
|  | Ethernet1 | 10.1.0.2/30 | s1 |

### BGP Routing {#bgp}

| Node | Router ID/<br />Neighbor | Router AS/<br />Neighbor AS | Neighbor IPv4 |
|------|------------------|---------------------:|--------------:|
| **s1** | 10.0.0.1 | 65000 |
| | s2 | 65000 | 10.0.0.2 |
| **s2** | 10.0.0.2 | 65000 |
| | s1 | 65000 | 10.0.0.1 |
