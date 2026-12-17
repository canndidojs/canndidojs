<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v10.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light-v10.svg">
  <img alt="Fabrício Candido. Administration student and developer." src="assets/banner-dark-v10.svg" width="100%">
</picture>

<p align="right"><sub><b>English</b> &nbsp;·&nbsp; <a href="https://github.com/canndidojs/canndidojs/blob/main/README.pt-BR.md">Português</a></sub></p>

Gravataí, RS, Brazil &nbsp;·&nbsp; Portuguese &nbsp;·&nbsp; Technical English &nbsp;·&nbsp; Administration + code

Administration student at **UNIASSELVI** and developer, based in Gravataí, Brazil. I split my day between the management spreadsheet and the code.

I like software that people actually use. The people who use the ERP I work on sit a few meters from me and tell me right away when something breaks, so I always start by asking how the process works today, where it gets stuck and who will use the screen.

**Now:** evolving the ERP at **Artuga Terraplenagem**, which the company uses every day, and studying for the **AWS Certified Cloud Practitioner** (CLF-C02).

<br>

### Tools

<table>
  <tr><td><b>Languages</b></td><td>JavaScript &nbsp;/&nbsp; TypeScript &nbsp;/&nbsp; SQL</td></tr>
  <tr><td><b>Front-end</b></td><td>React &nbsp;/&nbsp; HTML &nbsp;/&nbsp; CSS &nbsp;/&nbsp; Material UI</td></tr>
  <tr><td><b>Back-end</b></td><td>Node.js &nbsp;/&nbsp; REST APIs</td></tr>
  <tr><td><b>Cloud</b></td><td>AWS (studying)</td></tr>
  <tr><td><b>Tools</b></td><td>Git &nbsp;/&nbsp; GitHub &nbsp;/&nbsp; VS Code</td></tr>
</table>

<br>

### Artuga ERP

A Windows desktop system that replaced paper slips, spreadsheets and the "box of receipts" in the daily routine of an earthmoving company. I built it starting from the process: I ask how the work is done today, where it gets stuck and who will use the screen, and I take the feedback from the people who use it, a few meters from my desk.

**What it does**

- **Loads and measurement:** records the drivers' and operators' slips (ticket, plate, client, service, hours or m³) and generates the Excel measurement sheet in the company template, one per client per month.
- **Quotes:** numbered `ORC-0001`, with revisions and status, exported to Excel and PDF.
- **Receivables:** per client, what is closed, sent and paid; several notes at once, partial payments.
- **Invoices and bills:** drop a photo of a receipt and a local OCR (no internet) fills in the form. It never decides "paid" by itself. Installment bills, bank statement import (OFX) and suppliers.
- **Fleet:** vehicles, maintenance cost per km or hour, oil-change alerts.
- **Timesheet:** employees, monthly calculation, spreadsheet for the accountant and a printable PDF.

**Why it holds up**

- **125 releases**, each one logged in a changelog, with an update notice inside the app.
- **3 computers at once** on the same data folder: every record is its own file, writes are atomic (`fsync`), and there is an automatic daily backup.
- **44 automated test files** that open the real app, type on the keyboard and check the screen, the saved data and the spreadsheets, including malicious text typed into every field.

<sub>Screens below use fictitious data only.</sub>

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/erp/inicio.png" alt="Home screen" width="100%"></td>
    <td width="50%" valign="top"><img src="assets/erp/lancamentos.png" alt="Loads" width="100%"></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="assets/erp/orcamentos.png" alt="Quotes" width="100%"></td>
    <td width="50%" valign="top"><img src="assets/erp/a-receber.png" alt="Receivables" width="100%"></td>
  </tr>
</table>

<br>

### Selected work

<table>
  <tr>
    <td width="50%" valign="top"><b>Artuga ERP</b></td>
    <td width="50%" valign="top"><a href="https://github.com/canndidojs/emberbar"><b>Emberbar</b></a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><sub>Management system used daily at the company. Details above. Private code.</sub></td>
    <td width="50%" valign="top"><sub>Shows your Claude usage limits right in the Windows taskbar.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><code>React</code> <code>Node.js</code> <code>SQL</code></td>
    <td width="50%" valign="top"><code>Swift</code></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="https://github.com/canndidojs/agenda-obsidian"><b>Agenda Obsidian</b></a></td>
    <td width="50%" valign="top"><a href="https://github.com/canndidojs/Cadastros"><b>Cadastros</b></a></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><sub>Desktop agenda connected to Obsidian.</sub></td>
    <td width="50%" valign="top"><sub>Registration screens built with React, TypeScript and Material UI.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><code>HTML</code> <code>JavaScript</code></td>
    <td width="50%" valign="top"><code>React</code> <code>TypeScript</code> <code>Material UI</code></td>
  </tr>
</table>

<sub>Also: <a href="https://github.com/canndidojs/estudos-node">Node.js back-end studies</a> · <a href="https://github.com/canndidojs/lp-colina">Colina Tech landing page</a></sub>

<br>

<sub>Course: <b>CodeBoost</b> (<a href="https://github.com/canndidojs/codeboost-curso">exercises</a>)<br>Certification: <b>AWS Certified Cloud Practitioner</b> (CLF-C02), in progress</sub>

<br>

### How I work

- I understand the user's problem before choosing the technology.
- I prefer a simple screen people use over a pretty one nobody opens.
- What I learn in Administration about process, cost and control becomes business rules in code.
- I read documentation in English without a translator.

<br>

### GitHub stats

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=canndidojs&show_icons=true" alt="GitHub stats" height="165">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=canndidojs&layout=compact" alt="Top languages" height="165">
</p>

<br>

### Find me

[LinkedIn](https://www.linkedin.com/in/fabricio-candido) &nbsp;·&nbsp; [E-mail](mailto:cf.pessoal13@gmail.com)
