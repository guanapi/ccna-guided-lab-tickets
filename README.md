# CCNA Guided Lab Tickets (Cisco Packet Tracer)

A collection of **spoiler-free, ticket-based networking labs** designed for hands-on **CCNA** practice in **Cisco Packet Tracer**. Each lab is structured like a real IT/Network Support ticket—giving you topology requirements, addressing plans, and verification goals **without giving away CLI commands**—so you build active recall and real troubleshooting habits.

> **Why separate this from my solutions repo?** This repository keeps the challenges clean and spoiler-free. If you want to compare your work against my completed configs, verification screenshots, and troubleshooting notes, check out the companion portfolio repo linked in each lab below.

## How It Works

1. **Pick a lab** from the index below and open its `LAB_GUIDE.md`.
2. **Build from scratch** in Cisco Packet Tracer using only the requirements in the ticket (no copy-pasting solutions).
3. **Verify each level** using `show` commands, pings, and negative tests before moving on.
4. **Document what broke**—keeping track of your troubleshooting cases is one of the best ways to prepare for IT/networking interviews.
5. **Compare (optional)** against the reference solution repo once you finish a level or get genuinely stuck.

## Lab Index

| # | Lab | Level | Core Topics | Status | Solution Repo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | [**Enterprise HQ & Branch Network**](01-hq-and-branch-enterprise/LAB_GUIDE.md) | Beginner → Intermediate (5 progressive levels) | IP Addressing, VLANs & 802.1Q Trunks, Router-on-a-Stick, DHCP, NAT/PAT, OSPFv2 (Area 0), Management VLAN & SSHv2, Port Security, Blackhole VLAN 999, Standard & Extended ACLs | Available | [v1.0 Solution](https://github.com/[YOUR_GITHUB_USERNAME]/enterprise-network-lab-packet-tracer) |
| **02** | **Multi-Country Dual-Branch Network (v2.0)** | Intermediate | HQ + 2 remote branches in different countries, WAN links, dynamic routing expansion, Layer 2 redundancy & enterprise services | Planned | *TBD* |

## Repository Structure

```text
ccna-guided-lab-tickets/
├── README.md
├── 01-hq-and-branch-enterprise/
│   └── LAB_GUIDE.md
└── 02-multi-country-dual-branch/      # Coming soon
```

> *Tip:* Feel free to drop your own saved `.pkt` files, notes, or configs into a fork as you complete each level.

## Prerequisites

- **Cisco Packet Tracer** (free through [Cisco Networking Academy / Skills For All](https://www.netacad.com/cisco-packet-tracer)).
- Basic familiarity with navigating Cisco IOS CLI modes (`User EXEC`, `Privileged EXEC`, `Global Config`).
- *(Optional)* A GitHub account to track your configs and troubleshooting log as you go.

## Sharing Your Progress

If you try any of these labs and post your progress on LinkedIn or GitHub, feel free to tag me or share a link to your repo—I enjoy seeing different approaches and troubleshooting stories from other learners.

- **LinkedIn:** [YOUR_LINKEDIN_URL]
- **Portfolio & Lab Solutions:** [https://github.com/[YOUR_GITHUB_USERNAME]/enterprise-network-lab-packet-tracer](https://github.com/[YOUR_GITHUB_USERNAME]/enterprise-network-lab-packet-tracer)

## Contributing & Feedback

Spot a typo, an unclear requirement, or have an idea for a future ticket? Open an **Issue** or submit a **Pull Request**—suggestions that keep the guides clear without adding command spoilers are always welcome.

## License

This collection is shared for educational and practice purposes. Feel free to use, fork, and adapt the lab tickets for personal study or study groups (attribution appreciated).