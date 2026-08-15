# Nmap Mini Project — Analysis

## Objective

Assess one authorized lab VM to confirm reachability and identify exposed TCP services. This exercise focused on reconnaissance and interpretation rather than exploitation.

## Environment

- Scanner: Kali Linux
- Target: Authorized local virtual machine
- Target address at test time: private lab address `10.0.2.15`
- Primary tool: Nmap
- Assessment date: September 27, 2025

## Methodology

### 1. Identify the target

I confirmed the target VM's private address from the lab environment before scanning. Restricting the scan to the intended host prevented accidental testing of unrelated systems.

### 2. Confirm reachability

A host-discovery check confirmed that the target was online and reachable from Kali Linux.

### 3. Perform service discovery

I performed a service and version scan of the 1,000 most common TCP ports and saved the output for review.

## Finding

The host responded, but all tested TCP ports were closed or reset. No exposed services were identified within the tested port range.

A closed-port result is still useful evidence. It shows that the endpoint was reachable while not accepting connections on the scanned ports.

## Analyst interpretation

Possible explanations include:

- Host firewall rules were blocking or rejecting connections.
- Network services were disabled.
- The system was a workstation not intended to provide network services.
- The VM was newly deployed and had not yet been configured.

The scan alone cannot determine which explanation is correct. In an operational environment, I would compare the observation with the asset inventory, expected system role, firewall policy, and endpoint logs.

## Next steps

1. Confirm the host's intended role with the system owner or asset inventory.
2. Review firewall and endpoint telemetry.
3. Expand the port range only when authorized and operationally justified.
4. Compare future results for unexpected service exposure.
5. Escalate unexpected configuration differences for review.

## Limitations

- Only the most common TCP ports were assessed.
- UDP services were not evaluated.
- A closed port does not prove the entire host is secure.
- Results represent one point in time.

## Skills demonstrated

- Scope validation
- Host discovery
- TCP service scanning
- Evidence preservation
- Results interpretation
- SOC-oriented escalation reasoning

## Ethics

Testing was limited to an authorized local lab system. No exploitation, credential collection, or scanning of unrelated systems was performed.
