<p align="center">
  <a href="https://axionctrl.com/">
    <img src="https://axionctrl.com/_a/axionctrl-logo-horizontal.644ad7c5e5.svg" alt="AxionCtrl — Industrial IoT Control Boards, IP65 4G CAN T-Boxes & Private Cloud" width="320" />
  </a>
</p>

<h1 align="center">AxionCtrl — B2B Industrial IoT OEM Engineering Guides</h1>

<p align="center">
  <strong>OEM Control Boards &middot; IP65 4G Cat.1 CAN Bus T-Boxes &middot; One-UART RF Modules &middot; $0/Device/Year Private Cloud</strong>
</p>

<p align="center">
  <a href="https://axionctrl.com/">Website</a> &middot;
  <a href="https://axionctrl.com/water-iot">Water IoT</a> &middot;
  <a href="https://axionctrl.com/machinery-iot">Machinery Telematics</a> &middot;
  <a href="https://axionctrl.com/aroma-iot">Scent Diffuser IoT</a> &middot;
  <a href="https://axionctrl.com/compare/private-iot-platform-vs-saas">Private Cloud vs. SaaS TCO</a> &middot;
  <a href="https://axionctrl.com/en-18031-compliance">EN 18031 Readiness</a>
</p>

---

## Overview

This repository publishes **open, non-NDA B2B engineering reference guides, acceptance test matrices, and architecture checklists** from [AxionCtrl](https://axionctrl.com/) for global hardware OEMs, equipment operators, and technical procurement teams.

> **Supply Model:** B2B OEM hardware and private-ownership software platforms only (no consumer single-unit retail). Evaluation Kits (5–10 pcs) ship before volume production (standard MOQ: 500 pcs).  
> **NDA Protocol Notice:** Binary UART protocol frames, C reference SDKs, schematic pinout packages, and REST API / MQTT / Webhook integration specs are **not** published in public repositories—request them via [Evaluation Kit / NDA](https://axionctrl.com/#rfq-form) or `sales@axionctrl.com`.

---

## Three Core Product Lines

| Vertical | Flagship Hardware | Key Engineering Specs | Documentation |
| :--- | :--- | :--- | :--- |
| **Water Purifier IoT (WaaS)** | `AX-W600-4G`, `AX-W610-4GB`, `AX-W620-WB` | DC 24V / up to 5A booster pump, 9 DI / 4 DO, 2× TDS, 1× NTC, 3× UART, bare PCB (~105×75 mm) or retrofit box (~110×77×40 mm), standalone RTC offline expiry lock, anti-SIM bypass, 10–30 MB/mo typical | [Water IoT Hub](https://axionctrl.com/water-iot) · [Offline Lock Controller](https://axionctrl.com/water-iot/remote-lock-controller) |
| **AWP & Heavy Machinery Telematics** | `AX-M400C` (CAN OEM), `AX-M400R` (Relay Retrofit) | **IP65**, Operating `-30°C to +70°C` / Storage `-40°C to +85°C`, DC 9–36V wide voltage, isolated 120Ω CAN (J1939 DM1/DM2 + custom OEM/PLC), GPS/Galileo/GLONASS/BeiDou, staged safe immobilization, BLE 5.0 zero-signal unlock | [Machinery Hub](https://axionctrl.com/machinery-iot) · [CAN T-Box Specs](https://axionctrl.com/machinery-iot/can-bus-t-box) · [Hours Tracker](https://axionctrl.com/machinery-iot/equipment-hours-tracker) · [Equipment Tracker](https://axionctrl.com/machinery-iot/construction-equipment-tracker) |
| **Commercial Scent Diffuser IoT** | `AX-A200B`, `AX-A200W`, `AX-A200G`, `AX-A200P` | One binary UART protocol across three RF tiers: **BLE 5.0** (`AX-A200B`), **ESP32-C3 Wi-Fi+BLE** (`AX-A200W`: `18×25.5×3.0 mm`, `5 µA` deep-sleep, 3.3V TTL), **Standalone 4G LTE Cat.1** (`AX-A200G`: no BLE, QR onboarding, `40×27×1.6 mm`, 5V DC / 2A peak, **5V TTL UART**), plus `AX-A200P` turnkey PCBA with RFID oil authentication | [Aroma IoT Hub](https://axionctrl.com/aroma-iot) · [Control Board & Modules](https://axionctrl.com/aroma-iot/scent-diffuser-control-board) |

---

## 1. WaaS Water Purifier 8-Point Anti-Bypass Acceptance Checklist

Before deploying commercial RO rental controllers at scale, verify every edge case on your Evaluation Kit ([full guide](https://axionctrl.com/water-iot/remote-lock-controller)):

- [ ] **4G Disconnect / Weak Signal:** Battery-backed RTC enforces subscription expiry locally without internet access.
- [ ] **Physical SIM Removal / Swap:** Stored non-volatile expiry timestamp cannot be reset or extended by removing the Nano-SIM.
- [ ] **Main Power Cut & Reconnect:** Clock persists across power outages; expired units boot directly into the locked state.
- [ ] **Enclosure Tamper Detection:** Dedicated anti-tamper switch input logs unauthorized housing access.
- [ ] **Clock Rollback Protection:** Authenticated cloud time sync and monotonic expiry checks reject local time manipulation.
- [ ] **Firmware Protection:** Authenticated OTA verification and closed production debug ports block unsigned reflashing.
- [ ] **Expired-State Safe Behavior:** Cuts unauthorized dispensing outputs only while keeping local offline leak shutoff and 4G heartbeat active.
- [ ] **Automated Renewal Recovery:** Online payment triggers `<10s` automated 4G unlock (plus BLE local commissioning in zero-signal venues).

---

## 2. AWP / MEWP 3-State Safe Immobilization Boundary

Remote telematics immobilization must never compromise machinery safety or override OEM interlocks ([full guide](https://axionctrl.com/machinery-iot/equipment-hours-tracker)):

| Machine State | Safe Immobilization Response | Safety Guarantee |
| :--- | :--- | :--- |
| **Operating / Elevated** | Lock command queues as `Pending` — zero abrupt power or hydraulic cut | Operator retains full lowering, steering, and safe-descent control |
| **Safely Parked / Lowered** | Enforces staged restriction (e.g., Level 2 lift disable or next-start lockout) | Only activates after OEM controller confirms safe state |
| **Emergency / Fault** | Telematics yields immediately to hardware E-stop, tilt, and overload interlocks | Loss of 4G, BLE, or cloud never causes unexpected shutdown |

Comparing CAN Bus T-Boxes against generic GPS trackers? See the [12-point engineering comparison](https://axionctrl.com/compare/can-bus-t-box-vs-gps-tracker).

---

## 3. Private Cloud Ownership vs. Per-Device SaaS (5-Year TCO)

Unlike multi-tenant SaaS platforms that charge recurring per-unit fees indefinitely, AxionCtrl deploys directly into **client-owned AWS, Azure, or on-premise servers** with **$0/device/year recurring software fees (zero per-device royalties)** and standalone native iOS & Android apps published under the client's corporate App Store and Google Play accounts.

| Software Model | 3,000 Devices (5 Yrs) | 10,000 Devices (5 Yrs) | 50,000 Devices (5 Yrs) | Hardware & Vertical Apps Included? |
| :--- | :--- | :--- | :--- | :--- |
| **Low-Tier IoT SaaS ($0.30/dev/mo)** | $54,000 license only | $180,000 license only | $900,000 license only | No — generic dashboard only |
| **Vertical Fleet SaaS ($2.50–$12/dev/mo)** | $450,000 – $2,160,000 | $1,500,000 – $7,200,000 | $7,500,000+ | Vendor-branded; high lock-in |
| **Managed Private Cloud Rent ($1.5k–$4k/mo)** | ~$90,000+ rent | ~$132,000+ rent | ~$240,000+ rent | No — hosting only |
| **AxionCtrl Private Ownership** | **$0/device/year license** | **$0/device/year license** | **$0/device/year license** | **Yes** — OEM boards/T-Boxes + WaaS/AWP/Aroma apps |

*(Direct client AWS/Azure server bills and optional 10%/year SLA maintenance are budgeted transparently separately. Full breakdown: [Private IoT Platform vs. SaaS TCO](https://axionctrl.com/compare/private-iot-platform-vs-saas).)*

---

## 4. EU RED, EN 18031 & Cyber Resilience Act (CRA) Readiness

All AxionCtrl hardware follows a **Compliance-Ready Design** approach using pre-certified Tier-1 global 4G Cat.1 and RF modules, supporting accredited third-party test laboratories (**SGS, TÜV, Intertek**) on the OEM's finished product (`module certification ≠ finished-product certification`).

- **EN 18031-1 / Clauses 6.2.5.1 & 6.2.5.2:** Unique per-device identity provisioning, zero universal default passwords, authenticated BLE/local commissioning, closed production debug ports.
- **Transport & Updates:** TLS-encrypted MQTT / HTTPS, WPA2/WPA3 on `AX-A200W`, authenticated staged canary FOTA (`5% → 30% → 100%`).
- **GDPR & EU CRA (Dec 2027) Bridge:** Client-owned EU cloud hosting (e.g., AWS Frankfurt / Milan) removes opaque third-party SaaS data brokerage; versioned firmware traceability and optional patch SLA support long-lifecycle products.

Read the full compliance mapping: [EU RED & EN 18031 Readiness Guide](https://axionctrl.com/en-18031-compliance).

---

## Contact & Evaluation Kits

- **Website:** [https://axionctrl.com](https://axionctrl.com)
- **Engineering Desk:** `sales@axionctrl.com`
- **Machine-Readable Index:** [https://axionctrl.com/llms.txt](https://axionctrl.com/llms.txt)
- **Evaluation Kits & NDA Docs:** [Request via AxionCtrl](https://axionctrl.com/#rfq-form)
