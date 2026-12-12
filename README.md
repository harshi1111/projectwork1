## IoT-Enabled Specialized Farm Management System for Vetiver Cultivation
An integrated farm management platform and IoT sensing architecture tailored for long-cycle vetiver root cultivation, combining automated financial tracking, Aadhaar OCR farmer onboarding, environmental telemetry, and an illustrative root-growth model.

## About
Vetiver (*Chrysopogon zizanioides*) is a perennial root crop requiring 10 to 12 months to mature, with nearly all economic value realized in a single lump-sum harvest determined by dry root mass. Conventional farm management software is built for annual crops with above-ground yields and fails to handle prolonged pre-harvest expense tracking or sub-surface environmental visibility.

This project bridges that gap by pairing a **developed web-based management platform** with a **proposed ESP32-based IoT sensing layer**:
- **Management Layer (Developed):** A modular Next.js and TypeScript web application backed by Supabase (PostgreSQL) that automates farmer onboarding via Aadhaar OCR, organizes fields as individual projects, tracks expenses and sales across the full growing cycle, computes real-time Profit & Loss (P&L), and generates downloadable PDF/Excel reports.
- **Sensing & Growth Modeling Layer (Proposed & Simulated):** An ESP32 DevKit V1 sensor node architecture designed to log soil moisture, soil temperature, air temperature, and air humidity every 15 minutes into the shared database alongside an illustrative Python-based mathematical root-extension model.

## Features
- **Automated Farmer Onboarding (Aadhaar OCR):** Extracts farmer identity details from uploaded Aadhaar documents using Tesseract OCR with soft-delete archiving support.
- **Project-Based Field & Ledger Management:** Organizes individual plots/acreage as dedicated projects with categorized debit/credit tracking (labour, transport, tractor ploughing, manure, food, investment, and harvest sales).
- **Real-Time Profit & Loss (P&L) Analytics:** Automatically calculates per-project and farm-wide balances, available cash, and expense-vs-revenue breakdowns via interactive dashboard charts.
- **Automated Report Generation:** Filters transactions by customer, project, or custom date ranges and exports formatted financial summaries to PDF (via jsPDF) and Excel.
- **IoT Environmental Sensing Architecture:** Proposed 3.3V ESP32 DevKit V1 hardware node integrating capacitive soil moisture, DS18B20 waterproof soil temperature, and DHT11 air temperature/humidity sensors pushing JSON payloads over HTTPS POST.
- **Illustrative Root-Length Trajectory Simulation:** Python-implemented mathematical growth model linking soil temperature $g(T)$ and moisture $h(H)$ response functions to daily root extension.

## Requirements
- **Web Application Stack:** Next.js, TypeScript, React, jsPDF, Recharts / Chart.js, deployed on Vercel.
- **Backend & Database:** Next.js REST API Routes, Supabase (PostgreSQL), Tesseract OCR.
- **IoT Hardware & Firmware (Proposed):** ESP32 DevKit V1 (3.3V logic, 2.4 GHz Wi-Fi), Capacitive Soil Moisture Sensor v1.2, DS18B20 Waterproof 1-Wire Soil Temperature Probe ($4.7\text{ k}\Omega$ pull-up), DHT11 Digital Air Temp/Humidity Sensor ($10\text{ k}\Omega$ pull-up), 5V Solar/Battery/Adapter power supply, programmed in Arduino C++.
- **Growth Modeling & Simulation:** Python 3.x (NumPy, Matplotlib) for synthetic sensor generation and root-length trajectory simulation.
- **Development Tools:** Git / GitHub for version control and Visual Studio Code (VS Code) as the IDE.

## System Architecture
![End-to-End System Architecture](./combined-architecture.png)

*Architecture Overview:*
1. **Layer 1 – Physical Field:** Vetiver crop monitored by Capacitive Soil Moisture (GPIO 34), DS18B20 Soil Temp (GPIO 4), and DHT11 Air Temp/Humidity (GPIO 15) sensors.
2. **Layer 2 – Edge:** ESP32 DevKit V1 sampling at 15-minute intervals and transmitting JSON over HTTPS POST.
3. **Layer 3 – Cloud Data:** Supabase REST API & PostgreSQL (`farmers`, `projects`, `transactions`, `sensor_readings`, `reports`).
4. **Layer 4 – Application:** Next.js on Vercel running Aadhaar OCR, P&L Engine, Dashboard, and PDF Report Generator.
5. **Layer 5 – User:** Browser and mobile interface for farmers and administrators.

## Output

#### Output 1 - Farmer Management & Aadhaar OCR Onboarding
![Farmer Management Screen](./farmer-management-ui.png)

![Aadhaar OCR Extraction](./aadhaar-ocr-ui.png)

#### Output 2 - Main Financial Dashboard & Expense Tracking
![Main Financial Dashboard](./financial-dashboard.png)

#### Output 3 - Project-Specific Transaction Ledger
![Project Transaction Ledger](./transaction-ledger.png)

#### Output 4 - Automated Financial Report Preview & Export
![Automated Report Generation](./report-generation.png)

#### Output 5 - Illustrative Root-Length Trajectory Simulation (100 Days)
![Root Length Trajectory](./root-growth-simulation.png)

- **Simulated Root Extension (Day 100):** ~17.8 cm (based on synthetic 100-day soil moisture and temperature inputs; illustrative model output pending field calibration).

## Results and Impact
The IoT-Enabled Specialized Farm Management System streamlines long-cycle agricultural operations by eliminating manual ledger errors and giving vetiver farmers structured financial visibility across a 10-to-12-month pre-harvest window. By unifying Aadhaar-based farmer onboarding, project-level P&L accounting, and instant PDF/Excel reporting within a single platform, the system reduces administrative overhead and supports transparent decision-making ahead of single-harvest payouts.

Furthermore, linking environmental telemetry (`sensor_readings`) directly to field identifiers (`project_id`) establishes a scalable foundation for precision root-crop agronomy. Future deployment of ruggedized IP67/LoRaWAN sensor nodes and calibration of the root-growth model against physical field samples will enable predictive harvest-yield estimation for smallholder and commercial vetiver growers.

## Articles published / References
1. N. D. Yogendra *et al.*, "Performance of early maturing vetiver (*Chrysopogon zizanioides*) for productivity and nutrient use efficiency under different fertilizer levels," *Journal of Plant Nutrition*, vol. 49, no. 7, p. 1173, 2026.
2. J. K. Patil and V. S. Mandlik, "Enhanced Soil Classification and Moisture Monitoring System Using Raspberry Pi 3B+ with IoT Integration," in *Proc. 2025 IEEE DELCON*, 2025.
3. R. Pandurangan *et al.*, "An IoT-Enabled Smart Farming System Using LoRa: Integrating Meteorological and Sensor Data for Optimized Irrigation and Crop Health Monitoring," *Lecture Notes in Networks and Systems*, 2026.
4. R. Soni, M. Patel, A. Patel, and S. Joshi, "An IoT-Enabled Precision Agriculture Framework with Real-Time Environmental Monitoring and Automated Irrigation Control," in *Proc. 3rd Int. Conf. on Intelligent Cyber Physical Systems and Internet of Things (ICOICI)*, 2025, pp. 1307–1312.
5. S. Das *et al.*, "SoilSense: An IoT-Based Soil Health Monitoring System for Smallholder Farmers in Bangladesh to Support Sustainable Agriculture," in *Proc. 2025 7th Int. Conf. on Electrical Information and Communication Technology (EICT)*, Khulna, Bangladesh, 2025, pp. 1–6.
