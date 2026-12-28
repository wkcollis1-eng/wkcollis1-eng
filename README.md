# William Collis

**Residential Energy Systems & Data-Driven Home Automation**

I build, instrument, and analyze residential energy systems with engineering-grade rigor. My projects combine DIY hardware, statistical analysis, and open data.

---

## Projects

### ⚡ [LiFePO₄ Battery Bank Study](https://github.com/wkcollis1-eng/Lifepo4-Battery-Banks)
500Ah DIY battery bank with 301 days of continuous monitoring. Validates "architectural immunity" hypothesis for mixed-brand parallel cells. Quiescent drain measured from 1.79 million INA228 current samples. Includes 767k high-frequency samples, reproducible analysis scripts, and open datasets.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18452542.svg)](https://doi.org/10.5281/zenodo.18452542)

### 🔌 [DIY LiFePO₄ UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
12V, 10 Ah UPS for a Home Assistant host and cable modem. MOSFET ideal diode switchover (sub-millisecond by design), a custom ESP32-C3 monitor that coulomb-counts every outage, and automatic host shutdown before the battery runs out. Latest full discharge: 1 h 30 min (September 2026), with a capacity shortfall under investigation.

### 📡 [mmWave Presence Lighting Node](https://github.com/wkcollis1-eng/mmwave-presence-node)
24 GHz radar presence sensing for room lighting — it holds a person who is sitting still in the dark, which a PIR cannot see. HLK-LD2410C radar and a calibrated-lux VEML7700 on a XIAO ESP32-C3 carrier board, ESPHome firmware, control logic in Home Assistant. Custom 44 × 33 mm PCB, full design document with bench-measured corrections, and a documented commissioning and calibration method. In service in three rooms; project closed December 2026.

### 🌬️ [CO2 Monitor](https://github.com/wkcollis1-eng/CO2-Monitor)
NDIR CO2 sensing for two rooms, built to fail visibly: a sensor that stops answering reports a fault instead of a flat, healthy-looking number. Adafruit SCD30 and a XIAO ESP32-C3 in a Hammond 1551V4 enclosure, ESPHome firmware with self-calibration off and a bounded-reboot watchdog, checked by a host-side fault-injection harness. Bedroom node in service since October 2026; family-room node not built.

### 💧 [Leak Detector](https://github.com/wkcollis1-eng/Leak-Detector)
Floor-probe water leak sensing for the basement, kitchen and washing machine, built to tell dry from dead: a cut cable or a probe bolt that loses contact reports a fault, never a dry floor. Four-bolt M8 probe with an end-of-line resistor, read by a XIAO ESP32-C3 on a custom 18 × 22 mm PCB. One shared ESPHome firmware for all three nodes, with the wet/dry/fault logic tested on a PC. Draft firmware, boards not yet built.

### 🏠 [Home Assistant Config](https://github.com/wkcollis1-eng/home-assistant-config)
Production Home Assistant configuration implementing statistical process control (±2σ bounds) for HVAC efficiency monitoring. Every push validated by CI.

### 📊 [HVAC Performance Baseline](https://github.com/wkcollis1-eng/Residential-HVAC-Performance-Baseline-)
57-month energy study of a 2,440 ft² home in Connecticut. Establishes diagnostic baselines using verified utility data and runtime telemetry. 41.7 kBTU/ft²-yr (31% better than regional average).

---

## Approach

- **Open data** — Raw datasets published for reproducibility
- **Statistical rigor** — OLS regression, control charts, uncertainty quantification
- **Documentation** — Methodology, evidence maps, replication guides
- **DIY pragmatism** — Cost-effective solutions with measured performance

## 💝 Support This Work

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/wkcollis1-eng)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/wkcollis)

If these projects or datasets are useful to you, sponsorship funds continued instrumentation, monitoring hardware, and documentation.

---

*Connecticut, USA*
