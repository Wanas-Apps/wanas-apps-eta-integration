<div align="center">
  <img src="assets/WA-Logo_PP_Whilte.svg" alt="Wanas Apps Logo" width="320" style="background: #111; padding: 25px 35px; border-radius: 12px; margin-bottom: 20px; box-shadow: 0 4px 20px rgba(0,0,0,0.3);" />
  
  # Zoho Books — Egyptian Tax Authority (ETA) e-Invoicing & e-Receipt Integration Suite
  
  <p align="center">
    An enterprise-grade, high-performance <b>B2B SaaS integration suite</b> designed to bridge <b>Zoho Books</b> accounting workflows with the official <b>Egyptian Tax Authority (ETA) eInvoicing & e-Receipt V1.0 Portal</b>.
  </p>
  
  <p align="center">
    <a href="https://sdk.invoicing.eta.gov.eg/"><img src="https://img.shields.io/badge/ETA--eInvoicing-V1.0%20Compliant-red?style=for-the-badge&logo=goverment&logoColor=white" alt="ETA eInvoicing V1.0 Compliant" /></a>
    <a href="https://www.zoho.com/books/"><img src="https://img.shields.io/badge/Zoho%20Books-Sigma--Extension-green?style=for-the-badge&logo=zoho&logoColor=white" alt="Zoho Books Sigma Extension" /></a>
    <img src="https://img.shields.io/badge/Architecture-Hybrid%20Cloud%20%2B%20Local%20Daemon-blue?style=for-the-badge" alt="Hybrid Cloud Architecture" />
  </p>
</div>

---

## 🌟 Core Integration Features

This integration leverages a secure hybrid architecture that combines cloud serverless power with a local desktop cryptographic bridge.

<table width="100%">
  <thead>
    <tr>
      <th width="30%">🔌 ERP Extension (Zoho Books)</th>
      <th width="70%">Description & Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Direct Billing Interface</b></td>
      <td>Submit documents to the ETA directly from the Zoho Books Invoice/Credit Note/Debit Note detail view. No manual data reentry required.</td>
    </tr>
    <tr>
      <td><b>Smart Code Mapping</b></td>
      <td>Custom fields mapping standard Zoho Books items to official <b>EGS</b> (Egyptian Group System) and <b>GS1</b> codes.</td>
    </tr>
    <tr>
      <td><b>Org-Wide Settings</b></td>
      <td>Configure tax codes, activity codes, branch configurations, and API credentials directly inside your Zoho Books organization.</td>
    </tr>
    <tr>
      <td><b>Interactive UI Signals</b></td>
      <td>Instant toast notifications and validation banners inside Zoho Books showing document acceptance or warning codes.</td>
    </tr>
  </tbody>
</table>

<br />

<table width="100%">
  <thead>
    <tr>
      <th width="30%">🖥️ Local Desktop Companion</th>
      <th width="70%">Description & Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Hardware Token (HSM)</b></td>
      <td>Connects directly with local USB tokens and smart cards for detached cryptographic signatures.</td>
    </tr>
    <tr>
      <td><b>Embedded Local API Bridge</b></td>
      <td>A secure background local service that bridges browser-based Zoho Books actions with physical USB tokens.</td>
    </tr>
    <tr>
      <td><b>Silent System Tray App</b></td>
      <td>Autoruns silently in the system tray at user login with minimal system resource usage.</td>
    </tr>
    <tr>
      <td><b>Automatic Silent Installer</b></td>
      <td>Installer package with system tray autorun configurations for easy organization-wide deployment.</td>
    </tr>
  </tbody>
</table>

<br />

<table width="100%">
  <thead>
    <tr>
      <th width="30%">☁️ Secure Cloud Gateway</th>
      <th width="70%">Description & Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Payload Canonicalization</b></td>
      <td>Automatically canonicalizes invoices into the official ETA-mandated format.</td>
    </tr>
    <tr>
      <td><b>Bypass Cloud IP Constraints</b></td>
      <td>Coordinates local submission routes to bypass cloud-IP blocking restrictions, ensuring direct client-to-ETA connections.</td>
    </tr>
    <tr>
      <td><b>Rate-Limit Resilience</b></td>
      <td>Distributed queues and worker engines manage PDF printouts and bulk submissions to respect ETA’s strict API throttling limits.</td>
    </tr>
    <tr>
      <td><b>Schema Validation & Logging</b></td>
      <td>Advanced payload validation with secure database logging for auditability and compliance.</td>
    </tr>
  </tbody>
</table>

<br />

<table width="100%">
  <thead>
    <tr>
      <th width="30%">🔄 Real-time Synchronization</th>
      <th width="70%">Description & Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Out-of-Band Workflows</b></td>
      <td>Handshakes and signals sent in real time to the local companion app for background submissions, rejections, or document cancellations.</td>
    </tr>
    <tr>
      <td><b>Zero Manual Refresh</b></td>
      <td>Instant visual updates on invoice submission statuses inside your Zoho Books dashboard.</td>
    </tr>
  </tbody>
</table>

<br />

<table width="100%">
  <thead>
    <tr>
      <th width="30%">💳 Subscription Management</th>
      <th width="70%">Description & Features</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Licensing & Subscriptions</b></td>
      <td>Supports multiple licensing structures (starter, business, enterprise) with built-in subscription checkers and usage billing.</td>
    </tr>
  </tbody>
</table>

---

## 🛡️ Security & Compliance
* **Tenant Separation**: Strict multi-tenant data separation in the cloud database.
* **Zero Secret Sharing**: Private encryption keys and PINs are processed purely on the local machine and never transit through the cloud control plane.
* **Official Compliance**: Fully matches the Egyptian Tax Authority signature specifications and document templates.

---

## 🗺️ Architecture Overview

```mermaid
graph TD
    ZB[Zoho Books Cloud] <--> |1. Extension Actions| CAT_API[Cloud API Gateway]
    CAT_API <--> |2. Real-time Signaling| ABLY[Real-time Notification Cloud]
    ABLY <--> |3. Wakeup Signals| DAEMON[Local Desktop Companion]
    DAEMON --> |4. Secure Signature| TOKEN[USB Signature Token]
    DAEMON --> |5. Direct Submission| ETA[ETA Official Gateway]
```

> [!NOTE]
> For implementation details, developer documentation, or custom enterprise deployments, please contact the development team at Wanas Apps.
