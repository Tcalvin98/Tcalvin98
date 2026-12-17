# Hi, I'm Thozamile

<a href="https://www.linkedin.com/in/calvin-thozamile-82b3831b2"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:thozamilecalvin6@gmail.com"><img src="https://img.shields.io/badge/-Email-D14836?&style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://keyo.africa/"><img src="https://img.shields.io/badge/-keyo.africa-3B7A57?&style=for-the-badge&logo=googlechrome&logoColor=white" /></a>

**Software Developer & Network Engineer** · Kigali, Rwanda

I build software for businesses in Rwanda: gyms, shops, farms and property. Mostly TypeScript, Next.js and Postgres. I care about the parts that make it work day to day: offline tills, door hardware, mobile money and English/Kinyarwanda interfaces.

On the network side, I set up and secure business networks. That means configuring and troubleshooting Palo Alto firewalls, managing them centrally through Panorama, writing security policies, segmenting networks with VLANs, routing with OSPF and static routes, and connecting branches with NAT and IPsec site-to-site VPNs.

## Projects

| Project | What it is | Built with |
|---|---|---|
| **GymOS** | Membership, door access and front desk for FitnessPoint gyms in Kigali. In production. | Next.js, Prisma, Postgres, Raspberry Pi |
| **Retail POS** | Offline-first till and back office for a multi-store retailer | React, Next.js, Supabase, PowerSync |
| **Keyo Africa** | Social platform and marketplace for African farmers · [keyo.africa](https://keyo.africa/) | React, Vite, Supabase |

### GymOS

Runs every FitnessPoint branch from one system.

- **Front desk:** staff check members in by search or QR scan, take payments (cash, card, MTN MoMo, Airtel Money) and handle corporate visits with on-screen signatures on Wacom pads.
- **Door terminals:** a Node.js agent on a Raspberry Pi reads RFID cards, asks the server whether to open the gate and drives the door relay. If the connection drops, it keeps working and queues entries until it's back.
- **Member app:** an installable web app with a QR entry pass, class booking, workout plans and SMS sign-in.

### Retail POS

- **Till:** an offline-first PWA, so cashiers can keep selling when the internet is down. Sales sync later and are never counted twice.
- **Back office:** the owner manages stores, staff, products and reports.
- **Rules built into the database:** stock is a ledger that's never edited, only added to. Each store has its own currency (RWF or USD) and its own tax setup. Row-level security keeps staff to their own store.
- **Tests:** pgTAP tests cover the stock ledger, duplicate sales and every role's access.

### Keyo Africa (AgriConnect)

A mobile-first social platform for African farmers.

- A feed for farming tips and market updates
- Communities by crop and region
- A produce marketplace
- Local weather forecasts with farming advice

## Tools

### Languages & Frameworks
<div>
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?&style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/-React-20232A?&style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/-Next.js-000000?&style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/-Node.js-339933?&style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/-Vite-646CFF?&style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?&style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/-shadcn/ui-000000?&style=for-the-badge&logo=shadcnui&logoColor=white" />
</div>

### Data & Backend
<div>
  <img src="https://img.shields.io/badge/-PostgreSQL-4169E1?&style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/-Supabase-3FCF8E?&style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/-Prisma-2D3748?&style=for-the-badge&logo=prisma&logoColor=white" />
  <img src="https://img.shields.io/badge/-Upstash_Redis-00E9A3?&style=for-the-badge&logo=upstash&logoColor=white" />
  <img src="https://img.shields.io/badge/-PowerSync-1F2937?&style=for-the-badge" />
</div>

### Hosting & DevOps
<div>
  <img src="https://img.shields.io/badge/-Vercel-000000?&style=for-the-badge&logo=vercel&logoColor=white" />
  <img src="https://img.shields.io/badge/-Docker-2496ED?&style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/-Sentry-362D59?&style=for-the-badge&logo=sentry&logoColor=white" />
  <img src="https://img.shields.io/badge/-Vitest-6E9F18?&style=for-the-badge&logo=vitest&logoColor=white" />
  <img src="https://img.shields.io/badge/-pnpm-F69220?&style=for-the-badge&logo=pnpm&logoColor=white" />
  <img src="https://img.shields.io/badge/-Git-F05032?&style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/-GitHub-181717?&style=for-the-badge&logo=github&logoColor=white" />
</div>

### Network & Security
<div>
  <img src="https://img.shields.io/badge/-Palo_Alto_NGFW-FA582D?&style=for-the-badge&logo=paloaltonetworks&logoColor=white" />
  <img src="https://img.shields.io/badge/-Panorama-FA582D?&style=for-the-badge&logo=paloaltonetworks&logoColor=white" />
  <img src="https://img.shields.io/badge/-Cisco_IOS-1BA0D7?&style=for-the-badge&logo=cisco&logoColor=white" />
  <img src="https://img.shields.io/badge/-IPsec_VPN-4D4D4D?&style=for-the-badge" />
  <img src="https://img.shields.io/badge/-TLS-4D4D4D?&style=for-the-badge" />
  <img src="https://img.shields.io/badge/-TCP/IP-4D4D4D?&style=for-the-badge" />
</div>

### Hardware
<div>
  <img src="https://img.shields.io/badge/-Raspberry_Pi-A22846?&style=for-the-badge&logo=raspberrypi&logoColor=white" />
  <img src="https://img.shields.io/badge/-RFID_Access_Control-4D4D4D?&style=for-the-badge" />
</div>

## Networking

- Palo Alto firewalls: configuration, troubleshooting, security policy, Panorama
- Routing and switching: VLANs, OSPF, static routing, NAT, ACLs
- Protocols: TCP/IP, IPsec, TLS
- Network services: DHCP, DNS, IPsec VPN tunnels

## Certifications
<div>
  <img src="https://img.shields.io/badge/-PCNSE_(2023--2025)-FA582D?&style=for-the-badge&logo=paloaltonetworks&logoColor=white" alt="Palo Alto Networks Certified Network Security Engineer, 2023–2025"/>
</div>

<sub>Palo Alto Networks Certified Network Security Engineer, earned 2023 (expired 2025).</sub>

---

<sub>The client projects are private repos. I'm happy to walk through the code on a call.</sub>
