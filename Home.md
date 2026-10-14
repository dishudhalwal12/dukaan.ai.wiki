<div align="center">

# 🛍️ Dukaan.AI
### *Adaptive Commerce OS for Neighborhood Kirana Stores*

[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20PWA-1A1A1A?style=flat-square&logo=googlechrome&logoColor=E6E6FA)](https://github.com/dishudhalwal12/dukaan.ai)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Baileys%20Engine-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://github.com/WhiskeySockets/Baileys)
[![Frontend](https://img.shields.io/badge/Stack-React%2019%20%7C%20Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](https://react.dev/)
[![Language](https://img.shields.io/badge/Vernacular-7%20Indian%20Languages-E6E6FA?style=flat-square&labelColor=1A1A1A&color=E6E6FA)](https://github.com/dishudhalwal12/dukaan.ai)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

**Dukaan.AI** bridges neighborhood Kirana shops with everyday customers over WhatsApp, combining automated conversational ordering with a live merchant POS dashboard to deliver faster than quick-commerce dark stores.

[Overview](#overview) • [How It Works](#how-it-works) • [Core Pillars](#core-pillars) • [System Flow](#system-flow) • [Quick Setup](#quick-setup) • [Vernacular Support](#vernacular-support)

</div>

---

## Overview

Quick-commerce giants (Blinkit, Zepto, Instamart) are setting up centralized dark stores across Indian neighborhoods. Yet, independent Kirana stores have three unbeatable natural advantages:

* **Zero-Distance Proximity**: Located inside residential societies and colonies.
* **Generational Trust & Credit**: Decades of deep community relationships.
* **Immediate Stock**: Fresh milk, dairy, vegetables, and daily staples sourced every morning.

The missing link has been technology. Shopkeepers cannot afford complex software, and customers do not want another 100MB delivery app taking up phone storage.

> [!NOTE]
> Over 500 million people in India already use WhatsApp daily. Dukaan.AI eliminates app downloads entirely by turning WhatsApp into the shopping cart and receipt.

---

## System Flow

```mermaid
flowchart LR
    Customer["Customer<br/>(WhatsApp Text / Voice)"]
    Bot["Baileys Engine<br/>(Order Parsing & AI)"]
    POS["Shopkeeper POS<br/>(Live Chime & Dashboard)"]
    Fulfill["Hyperlocal Delivery<br/>(< 15 min dispatch)"]

    Customer -->|Sends list or voice note| Bot
    Bot -->|Structured JSON order| POS
    POS -->|One-tap accept| Bot
    Bot -->|Confirmation message| Customer
    POS -->|Dispatched| Fulfill