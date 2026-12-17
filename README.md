## Hi, I'm Thozamile

I'm a software developer and network engineer.

I build software for businesses in Rwanda: gyms, shops, farms and property. Mostly TypeScript, Next.js and Postgres. I care about the parts that make it work day to day: offline tills, door hardware, mobile money and English/Kinyarwanda interfaces.

On the network side, I set up and secure business networks. That means configuring and troubleshooting Palo Alto firewalls, managing them centrally through Panorama, writing security policies, segmenting networks with VLANs, routing with OSPF and static routes, and connecting branches with NAT and IPsec site-to-site VPNs. I earned the Palo Alto Networks PCNSE certification in 2023.

Based in Kigali.

---

### What I'm working on

**GymOS** · *in production at FitnessPoint gyms, Kigali*

Runs every FitnessPoint branch from one system.

- **Front desk:** staff check members in by search or QR scan, take payments (cash, card, MTN MoMo, Airtel Money) and handle corporate visits with on-screen signatures on Wacom pads.
- **Door terminals:** a Node.js agent on a Raspberry Pi reads RFID cards, asks the server whether to open the gate and drives the door relay. If the connection drops, it keeps working and queues entries until it's back.
- **Member app:** an installable web app with a QR entry pass, class booking, workout plans and SMS sign-in.

`Next.js` `TypeScript` `Prisma` `Postgres` `NextAuth` `Africa's Talking` `Upstash` `Sentry` `Raspberry Pi`

---

**Retail POS** · *inventory and point of sale for a multi-store retailer*

- **Till:** an offline-first PWA, so cashiers can keep selling when the internet is down. Sales sync later and are never counted twice.
- **Back office:** the owner manages stores, staff, products and reports.
- **Rules built into the database:** stock is a ledger that's never edited, only added to. Each store has its own currency (RWF or USD) and its own tax setup. Row-level security keeps staff to their own store.
- **Tests:** pgTAP tests cover the stock ledger, duplicate sales and every role's access.

`React` `Vite` `Next.js` `Supabase` `PowerSync` `pnpm monorepo` `Vitest` `pgTAP`

---

**Keyo Africa** (AgriConnect) · [keyo.africa](https://keyo.africa/)

A mobile-first social platform for African farmers.

- A feed for farming tips and market updates
- Communities by crop and region
- A produce marketplace
- Local weather forecasts with farming advice

`React` `TypeScript` `Vite` `Supabase` `Zustand` `Leaflet` `Tailwind`

---

### Tools I use most

TypeScript · React · Next.js · Postgres · Supabase · Prisma · Tailwind · Vercel · Docker · Git

### Networking

- **Palo Alto Networks Certified Network Security Engineer (PCNSE)**, 2023–2025
- Palo Alto firewalls: configuration, troubleshooting, security policy, Panorama
- Routing and switching: VLANs, OSPF, static routing, NAT, ACLs
- Protocols: TCP/IP, IPsec, TLS
- Network services: DHCP, DNS, IPsec VPN tunnels

### Reach me

[LinkedIn](https://www.linkedin.com/in/calvin-thozamile-82b3831b2) · [thozamilecalvin6@gmail.com](mailto:thozamilecalvin6@gmail.com)

<sub>The client projects are private repos. I'm happy to walk through the code on a call.</sub>
