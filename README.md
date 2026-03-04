# AegisNet

*(this is a temporary README while the project is under development)*

Identity-Aware VPN Overlay with Observable DNS Control

AegisNet is a reproducible infrastructure project that combines:

- StrongSwan (IKEv2/IPsec) identity-based VPN
- FreeRADIUS + OpenLDAP authentication backend
- CoreDNS as enforced DNS control plane
- Network segmentation and firewall enforcement
- Full observability stack (Prometheus, Grafana, Loki, OpenTelemetry)
- Infrastructure as Code (Terraform + Ansible)

The objective is to simulate a realistic enterprise-grade remote access architecture with complete telemetry visibility and security enforcement.

---

# 1. Architecture Overview

Client
→ StrongSwan VPN Gateway (IKEv2 + EAP)
→ RADIUS
→ LDAP
→ Private Network
→ CoreDNS (forced resolver)
→ Internet

All components export metrics and logs to a centralized observability stack.

Zones:

- Public Zone (VPN Entry)
- Identity Zone (RADIUS + LDAP)
- Private Network Zone
- DNS Control Plane
- Observability Zone

---

# 2. Core Components

## VPN Layer

- StrongSwan (IKEv2)
- Per-user authentication via EAP
- RADIUS integration
- LDAP-backed identity
- Optional certificate-based authentication

Features:

- Per-user IP allocation
- Group-based policy routing
- Tunnel accounting
- Rekeying and PFS enforcement

---

## Identity Layer

- FreeRADIUS
- OpenLDAP

Authentication Flow:

Client → StrongSwan → RADIUS → LDAP bind

Capabilities:

- Centralized credential store
- Group-based access policies
- Accounting logs
- Revocation simulation

---

## DNS Control Plane

- CoreDNS
- Prometheus metrics plugin
- Cache plugin
- Logging enabled
- Optional DNSSEC validation

Enforcement:

- All outbound DNS traffic forced through CoreDNS
- External resolvers blocked
- DoH/DoT bypass mitigation

Advanced Tasks:

- Cache hit ratio monitoring
- NXDOMAIN rate analysis
- Domain entropy anomaly detection
- High-frequency query detection
- DNS risk scoring per client

---

## Network Segmentation

- Firewall rules (iptables/nftables)
- Public exposure limited to VPN port
- DNS restricted to internal clients
- Lateral movement prevention
- NAT and routing enforcement

---

## Observability Stack

- Prometheus
- Grafana
- Loki
- OpenTelemetry Collector
- Optional Tempo

Telemetry Sources:

VPN:
- Active tunnels
- Failed authentications
- Rekey frequency
- Per-user traffic

DNS:
- QPS
- Blocked percentage
- Cache hit ratio
- Response codes
- Entropy anomaly metrics

Firewall:
- Dropped packets
- Rule hit counts

System:
- CPU
- Memory
- Network throughput

Dashboards:

- Identity Access Overview
- DNS Control Metrics
- Security Events
- End-to-End Flow Correlation

---

# 3. Infrastructure as Code

Provisioning:

- Terraform: VM provisioning and networking
- Ansible: configuration management
- Helm: observability deployment (if Kubernetes used)

Optional:

- ArgoCD for GitOps
- CI pipeline validating configs

---

# 4. Security Simulation

Test Scenarios:

- Brute-force authentication attempts
- User revocation
- DNS bypass attempt (external resolver)
- High-entropy DNS queries (tunneling simulation)
- Lateral movement attempt
- Excessive query rate from single client

Objective:

Validate detection via dashboards and metrics.

---

# 5. Project Phases

Phase 1: Infrastructure provisioning
Phase 2: StrongSwan baseline tunnel
Phase 3: RADIUS + LDAP integration
Phase 4: CoreDNS deployment and enforcement
Phase 5: Observability integration
Phase 6: Attack simulation and correlation
Phase 7: Hardening and automation

---

# 6. Deliverables

- Architecture diagram
- Threat model documentation
- Performance benchmarks
- Observability dashboards
- Terraform modules
- Ansible roles
- Custom exporters (if implemented)
- Incident simulation report

---

# 7. Learning Objectives

- Enterprise-grade IPsec configuration
- Identity-bound network access
- DNS as a security control plane
- Observability architecture design
- Log and metric correlation
- Infrastructure reproducibility
- Failure and attack simulation

---

# 8. Future Extensions

- eBPF-based flow monitoring
- mTLS internal service mesh
- Automated certificate rotation
- Zero-trust policy engine
- Performance benchmarking under load

---

AegisNet is designed to move beyond lab-level experimentation and into production-grade systems thinking: enforce identity, control DNS, segment networks, and observe everything.