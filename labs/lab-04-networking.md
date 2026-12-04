# Lab 4: Hub and spoke networking (OLY-005)

**Domain:** 4. Implement and manage virtual networking

## Scenario
The finance app's web tier runs in a hub VNet behind an internal load balancer, and its app tier runs in a spoke VNet. The tiers talk over peering and find each other by name. No VM gets a public IP.

## What I built
- `vnet-hub` (10.10.0.0/16) and `vnet-spoke` (10.20.0.0/16), peered in both directions
- Three Ubuntu VMs with no public IPs, managed through **Run command**
- Subnet-level NSGs, plus a rule that denies ICMP from the hub
- The private DNS zone `olympus.internal`: autoregistration on the hub link, resolution only on the spoke link
- A Standard internal load balancer with an HTTP health probe across two zones

## What I learned
- NSGs are stateful. The reply to a connection a VM started is allowed back in without an inbound rule.
- IP flow verify only tests TCP and UDP. Use NSG diagnostics for ICMP.
- A VNet link gives resolution. Autoregistration only decides whether that VNet's VMs create their own records.
- New VNets in 2026 use private subnets by default. VMs need a NAT gateway, Load Balancer outbound rules, or a public IP to reach the internet. A working ping proves nothing about TCP.
- The load balancer hashes each new connection; it isn't round-robin. Six requests can all land on one VM.
- A probe on the wrong port marked two healthy servers Down and stopped all traffic.

## Incidents during the lab
VM quota was 0 on a new subscription. I deleted the whole resource group by mistake. A peering showed as connected when it didn't exist. Details are in [troubleshooting.md](../troubleshooting.md).
