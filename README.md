# Anshu1 ELECTRA — Embedded Systems, IoT & Circuit Engineering Lab

**Anshu1 ELECTRA** is a browser-based electrical engineering, IoT simulator, and firmware IDE workbench designed for GitHub Pages deployment.

## Core Capabilities

1. **Hardware-Free Circuit & IoT Simulator**
   - **109,000+ Indexed Components:** ESP32 DevKit V1, ESP32-S3, ESP32-C3, Arduino Uno R3, Arduino Nano, Raspberry Pi Pico, STM32, 88,200+ E24 Resistors, 11,700+ Capacitors, DHT22, HC-SR04 Ultrasonic, LDR, PIR Motion, OLED SSD1306, 16×2 I2C LCD, 7-Segment, NeoPixel Ring, SG90 Servo, DC Motor, Piezo Buzzer, 5V Relay.
   - **Multiple Views:** 2D Lab Bench, 3D Isometric Bench Tilt, and Netlist & BOM export view.
   - **Firmware Sandbox:** Live C++/Arduino transpiler supporting `pinMode`, `digitalWrite`, `analogWrite`, `digitalRead`, `analogRead`, `pulseIn`, `tone`, `Servo`, `DHT`, `Adafruit_SSD1306`, `LiquidCrystal_I2C`, UART Serial Monitor, Logic Scope, and Circuit Doctor diagnostics.
   - **8 Readymade Projects:** Climate Station, Ultrasonic Parking Radar, PWM Breathing LED, LDR Streetlight + Relay, Servo & RGB Mixer, I2C LCD Counter, PIR NeoPixel Alarm, and Autonomous Obstacle-Avoidance Rover.

2. **Built-in Simulator Doubt Chatbox + Full AI IDE Helper**
   - **GitHub-First Search:** Searches public GitHub repositories (`api.github.com`) first for matching ESP32/Arduino projects and feeds README context before synthesizing solutions.
   - **Multi-Model AI Routing:**
     - NVIDIA (`nvidia/nemotron-3.5-super-vl-120b-a12b`)
     - Google Gemini (`gemini-3.8-flash`)
     - Groq (`openai/gpt-oss-20b`)
     - OpenRouter (`nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`)
     - Free Keyless Fallback + Local Engineering Solver
   - **Account Login & Saved History:** Email + password login with SHA-256 hashing and per-account local persistence for chat threads, simulator doubts, and saved circuits.

3. **Electronics 101, Learn ESP32 & Robot Build Lab**
   - Interactive 30-pin ESP32 Explorer with ADC1/ADC2 & boot strapping warnings.
   - Beginner → Intermediate → Advanced encyclopedia for every component & jumper wire convention.
   - Interactive calculators (LED Resistor, 4-Band Color Decoder, 5V→3.3V Voltage Divider, RC Time Constant) and Robot Assembly breakdowns.

---

## Local Development

```bash
npm install
npm run dev
```

## Deploy to GitHub Pages

1. Push this entire `anshu1-electra` folder to a GitHub repository on the `main` branch.
2. In your GitHub repo go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. The included `.github/workflows/deploy.yml` workflow builds `dist/` and deploys automatically to GitHub Pages.

## Optional: Hide API Keys Using Cloudflare Worker

Instead of entering API keys in browser **API Settings**, deploy `cloudflare-worker/worker.js` to Cloudflare Workers with your secrets (`NVIDIA_API_KEY`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`) and paste the Worker URL into **API Settings → Optional Cloudflare Worker Proxy URL** (or set `VITE_AI_PROXY_URL`).
