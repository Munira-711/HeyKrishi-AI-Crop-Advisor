<div align="center">

<img src="assets/logo.png" alt="HeyKrishi logo" width="180">

# HeyKrishi: AI Crop Advisor

**হেইকৃষি • ফসলের এআই বন্ধু**

Crop disease identification and weather-based spray advice for Bangladeshi farmers.

Developed by **Team Potato**

</div>

---

## 📌 The Problem

In Bangladesh, farmers suffer heavy setbacks when crop diseases go untreated early and sudden rain ruins mistimed chemical sprays.

- Identifying crop diseases is difficult.
- Generic agricultural advice lacks local context.
- Farmers need accessible Bangla guidance.
- Disease symptoms and local weather risks are rarely connected.

## 🌱 Our Solution

HeyKrishi is a mobile web app that connects crop disease identification with weather-based spray recommendations, designed with Bangla-speaking smallholder farmers in mind.

> **Project status:** This is a hackathon prototype. The screens use sample data to demonstrate the user flow. The disease model, live weather source and agronomist routing described below are not part of these HTML files.

## 📱 App Screens

| Screen | File | What it shows |
|---|---|---|
| Launch | `heykrishi_launch_screen.html` | Branded loading screen |
| Login | `heykrishi_farmer_login.html` | Sign in with phone number and PIN, or Krishi Co-op ID |
| Home | `heykrishi_farmer_dashboard.html` | Alerts, weather, spray advice and disease & solution log |
| Home (Bangla) | `heykrishi_farmer_bangla.htm` | Bangla version of the home dashboard |
| Scan | `heykrishi_crop_disease_scanner.html` | Crop selection, leaf photo capture and upload |
| Weather | `heykrishi_weather_spray_advice.html` | 48-hour spray windows and fungal outbreak watch |
| Chat | `heykrishi_krishibondhu_ai_chat.html` | KrishiBondhu AI chat with suggested questions |
| History | `heykrishi_scan_history.html` | Past scans, recommended actions and follow-up status |

## ✨ Key Features

- **Crop disease scanning:** Choose potato, rice, tomato or wheat, then frame one affected leaf. The intended result includes the disease name, a confidence score and a short remedy.
- **Weather-based spray advice:** For example, *"Hold spray, rain at 5 PM"* or *"Safe window, tomorrow 7 AM."*
- **KrishiBondhu AI:** Designed for questions about symptoms and spray timing, with answers farmers can listen to in Bangla.
- **Scan history:** Review past scans and what was done about them.
- **Agronomist support:** Low-confidence scans will be routed to a local agronomist for review.
- **Low-bandwidth goal:** Designed to work on 2G and 3G networks.

## 🏗️ Architecture

```mermaid
flowchart LR
    F[Farmer] --> A[Mobile Web App]
    A --> B[Backend]
    B --> M[AI Disease Model]
    M --> R[Disease Identification and Remedy]
    M -->|Low confidence| G[Local Agronomist Review]
    W[Live Weather Data] --> B
    B --> S[Spray Risk Analysis]
    S --> P[Spray Recommendation]
```

| Component | Role | In this prototype |
|---|---|---|
| Frontend | HTML mobile web app | ✅ Included |
| Backend | Application processing and model integration | Not in these files |
| AI disease model | Image classifier trained on labeled crop leaf images | Not in these files |
| Weather integration | Live data for spray recommendations | Sample data only |
| Agronomist review | Handles low-confidence scans | Planned |

## 🚀 Getting Started

An internet connection is needed because the pages load Tailwind CSS, fonts and images from the web.

```bash
git clone https://github.com/Munira-711/HeyKrishi-AI-Crop-Advisor.git
cd HeyKrishi-AI-Crop-Advisor
python -m http.server 8000
```

Then open `http://localhost:8000/heykrishi_launch_screen.html` in your browser. Use the mobile device view in your browser's developer tools for the intended layout.

Each screen is a separate page, so open other screens using the file names in the table above.

## 📂 Project Structure

```text
.
├── README.md
├── assets/
│   └── logo.png
├── heykrishi_launch_screen.html
├── heykrishi_farmer_login.html
├── heykrishi_farmer_dashboard.html
├── heykrishi_farmer_bangla.htm
├── heykrishi_crop_disease_scanner.html
├── heykrishi_weather_spray_advice.html
├── heykrishi_krishibondhu_ai_chat.html
└── heykrishi_scan_history.html
```

## 🌍 Sustainable Development Goals

| Goal | Target | How HeyKrishi supports it |
|---|---|---|
| **SDG 2: Zero Hunger** | 2.4: Sustainable and resilient agriculture | Early crop disease identification and accessible agricultural guidance |
| **SDG 13: Climate Action** | 13.1: Climate resilience | Timely, weather-based spray recommendations |

## 🔭 Future Development

HeyKrishi focuses on potato, rice, tomato and wheat, with the flexibility to add new diseases as they are identified.

## 💼 Business Model

- **Free for smallholder farmers**
- **Agribusiness subscriptions**
- **Microfinance partners**
- **Verified agricultural dealer commissions**

## ⚠️ Disclaimer

Remedies and dosages shown in the prototype are sample content. Confirm any chemical treatment with a qualified agronomist and follow the product label.

## 👥 Team

**Team Potato**

---

<div align="center">

**HEYKRISHI — AI CROP ADVISOR**

</div>
