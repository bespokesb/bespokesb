# Bespoke Integrated Sdn Bhd

<div align="center">
  <h1>🏢 Bespoke Integrated Sdn Bhd</h1>
  <p><b>Tailored Enterprise Systems • Web & App Development • Server Performance Tuning • Control Panel Solutions</b></p>

  <p>
    <a href="https://hornetcloud.io"><img src="https://img.shields.io/badge/Server_Panel-HornetCloud-0052CC?style=for-the-badge&logo=serverless&logoColor=white" alt="HornetCloud Panel"></a>
    <a href="https://hdir.my"><img src="https://img.shields.io/badge/Event_Management-HDir-00875A?style=for-the-badge&logo=eventbrite&logoColor=white" alt="HDir Platform"></a>
    <img src="https://img.shields.io/badge/Location-Malaysia-CC0000?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Malaysia">
  </p>
</div>

---

## 🌟 About Us

**Bespoke Integrated Sdn Bhd** is a premier technology and cloud engineering company based in Malaysia. We specialize in architecting end-to-end custom software solutions, enterprise web systems, high-availability server performance tuning, and proprietary server control panels. 

With deep technical expertise in both software engineering and infrastructure management, we empower organizations with high-performance, resilient, and scalable digital platforms.

---

## ⚙️ Core Services & Capabilities

| Service | Overview & Details |
| :--- | :--- |
| 💻 **Custom System & Web Development** | Architecting robust web applications, enterprise management portals, microservices, and specialized software tailored to business workflows. |
| ⚡ **Server Tuning & Performance Optimization** | Deep Linux kernel optimization, high-concurrency web server tuning (Nginx, LiteSpeed, Apache), database index & caching optimization (PostgreSQL, MySQL, Redis), and security hardening. |
| 🖥️ **Control Panel & Hosting Infrastructure** | Engineering custom server control panels, automated site provisioning systems, SSL automation, and server fleet monitoring. |
| 🎟️ **Event & Directory Systems** | Scalable event registration engines, digital ticketing, attendee directory management, and real-time tracking systems. |

---

## 🚀 Featured Platforms & Products

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🐝 HornetCloud</h3>
      <p><b>Proprietary High-Performance Server Management Panel</b></p>
      <p>HornetCloud is our in-house developed server panel built for modern server administration. It delivers effortless web server configuration, domain management, automated SSL certificates, security firewall controls, and real-time resource monitoring with maximum speed and security.</p>
      <p>🔗 <b>Website:</b> <a href="https://hornetcloud.io">https://hornetcloud.io</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>📅 HDir</h3>
      <p><b>Comprehensive Event & Directory Management System</b></p>
      <p>HDir is a full-featured event management system engineered to handle large-scale events, participant registrations, custom directory listings, ticket validation, and attendance tracking with high concurrency support.</p>
      <p>🔗 <b>Website:</b> <a href="https://hdir.my">https://hdir.my</a></p>
    </td>
  </tr>
</table>

---

## 💼 Featured Projects & Key Clients

We take pride in having successfully built and delivered key mission-critical systems for prominent foundations, state agencies, and enterprise clients:

- 🏛️ **LZNK (Lembaga Zakat Negeri Kedah)** – Enterprise digital management platforms & automated zakat distribution ecosystems.
- 💳 **Zakat Anda** – Comprehensive online zakat calculation, donation tracking, and payment system platform.
- ⚙️ **PIOS** – Specialized operations management & innovation platform.
- 🌐 ...and many more public and private sector projects!

---

## 🎮 Git Contributions — Animated Sokoban Push Block

*Solving challenges and pushing commits block-by-block!*

<div align="center">
  <img src="./sokoban-contributions.svg" alt="Bespoke Integrated Sokoban Contribution Graph Animation" width="100%">
</div>

<details>
<summary>💡 <b>Automate with GitHub Actions (Optional Setup)</b></summary>

<br>

To automatically generate and update your contribution animation via GitHub Actions, add `.github/workflows/sokoban.yml` with the following workflow:

```yaml
name: Generate Sokoban Contribution Graph

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Generate Sokoban Graph
        uses: Platane/snk@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            sokoban-contributions.svg
      - name: Commit and Push SVG
        run: |
          git config --global user.name 'github-actions[bot]'
          git config --global user.email 'github-actions[bot]@users.noreply.github.com'
          git add sokoban-contributions.svg
          git commit -m "Update Sokoban contribution graph animation" || exit 0
          git push
```
</details>

---

## 📬 Contact & Connect

<div align="center">
  <p><b>Bespoke Integrated Sdn Bhd</b></p>
  <p>
    🌐 <b>HornetCloud:</b> <a href="https://hornetcloud.io">hornetcloud.io</a> &nbsp;|&nbsp;
    📅 <b>HDir:</b> <a href="https://hdir.my">hdir.my</a> &nbsp;|&nbsp;
    📍 <b>Location:</b> Malaysia
  </p>
</div>
