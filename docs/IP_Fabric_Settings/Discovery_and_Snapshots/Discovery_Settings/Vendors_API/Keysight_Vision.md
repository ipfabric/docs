---
description: This section contains information on how to set up API discovery for Keysight Vision.
---

# Keysight Vision

Starting from version `8.4`, IP Fabric discovers Keysight Vision network packet
brokers through their HTTPS Web API. This feature can be activated using [a
feature
flag](../../../../System_Administration/Command_Line_Interface/Feature_Flags.md#keysight-vision-discovery).

!!! warning "Experimental Feature"

    Keysight Vision discovery is a new and experimental feature. Although IP
    Fabric strives for the best result, IP Fabric still can't guarantee 100%
    success on experimental features.

IP Fabric connects to the Web API of each appliance directly. A central
manager, such as Keysight Vision Orchestrator, is not used.

## Supported Models

- **Keysight Vision Edge 10S** (`E10S`), software version `6.12` (verified with
  `6.12.1.5`)
- Standalone appliances and members of an Integrated Fabric Controller (IFC)
  cluster

## Requirements

- The Web API on HTTPS port `8000` must be reachable from IP Fabric. If the
  appliance limits management access to a list of source addresses, add the IP
  Fabric appliance to that list.
- A Vision user account. A read-only account is enough for every task except
  the configuration backup: the appliance exports its configuration only for an
  account with the administrator role.
- The appliance presents a self-signed certificate by default. Unless you
  installed a trusted certificate, disable [Reject Unauthorized
  Certificates](index.md#reject-unauthorized-certificates).

## How to Add Keysight Vision to API Discovery

- Navigate to **Settings --> Discovery & Snapshots --> Discovery Settings -->
  Vendors API**.
- Click **+ Add**.
- From the list, choose `Keysight Vision`.
- Fill in:
  - **Username** and **Password** used to log in to all listed appliances
  - **Base URLs** line separated list of appliance URLs sharing the same
    username and password, with the scheme, host, and port only (e.g.,
    `https://vision-ip-address:8000`)
  - [**Slug**](index.md#slug-and-comment)
  - [**Comment**](index.md#slug-and-comment)
- Optionally, enable **Auto-detect devices** to also discover appliances found
  in the ARP, IPv6 neighbor, and LLDP tables of discovered devices by their MAC
  address prefix (**OUIs**, `00:1B:6E` by default). Detection is limited to
  **Include networks** without **Exclude networks**, and the Web API is
  reached on **Web API port** (`8000` by default).

## IFC Cluster Members

- Add each cluster member you want to discover as its own base URL. A member
  reports its own ports, transceivers, and LLDP neighbors, with the member
  prefix in port names (for example `S1-P01`).
- Cluster-wide port groups and filters, and the cluster part of the
  configuration backup, are read from the controller member only. Add at least
  the controller.

## Known Limitations

- Uptime and the last reload time are not available: the Web API does not
  expose them.
- A port that receives mirrored traffic (for example, from a SPAN session) also
  reports the LLDP neighbors of the mirrored link.
- Filters hidden by Vision access control are not collected.
- Filters whose ports belong to several IFC cluster members were not verified
  on hardware.

For the technologies collected from Keysight Vision, see the [Feature
Matrix](https://matrix.ipfabric.io/).
