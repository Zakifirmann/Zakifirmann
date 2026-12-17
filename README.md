<div align="center">

# Muhammad Zaki Firmansyah (`@Zakifirmann`)

### Computer Engineering Undergraduate · Embedded AI, Computer Vision & Systems Infrastructure

[![Universitas Brawijaya](https://img.shields.io/badge/FILKOM-Universitas_Brawijaya-1E3A8A?style=for-the-badge&logo=academia&logoColor=white)](https://filkom.ub.ac.id/)
[![Internship Status](https://img.shields.io/badge/Open_to-AI%2FML_%26_IoT_Internships-16A34A?style=for-the-badge)](mailto:firmansyahmuhammadzaki@gmail.com)
[![Email](https://img.shields.io/badge/Email-firmansyahmuhammadzaki%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:firmansyahmuhammadzaki@gmail.com)

</div>

---

## About Me

I am a **5th-semester Computer Engineering (S1 Teknik Komputer)** student at **Faculty of Computer Science (FILKOM), Universitas Brawijaya**, focused on building end-to-end systems that bridge **applied Machine Learning / Computer Vision**, **embedded IoT hardware**, **production-minded Python APIs**, and **automated infrastructure**.

- **Applied AI & Embedded Vision:** Training and optimizing lightweight CV models (`MobileNetV2`, `ONNX Runtime`, `INT8` quantization) and validating them on real microcontroller camera captures rather than stopping at notebook accuracy.
- **Secure IoT & Edge Systems:** Designing state-machine firmware on `ESP32-S3` and `ESP32` microcontrollers with `MQTT over TLS (8883)`, CA certificate pinning, and `HTTPS OTA` firmware updates.
- **Backend & Test Discipline:** Shipping `FastAPI` + `SQLite` services with parameterized SQL analytics, structured Git feature-branch workflows, and automated `pytest` / `unittest` suites.
- **Infrastructure & Observability:** Automating multi-VM clusters with `Terraform`, `Ansible`, `Docker`, `Nginx` load balancing, and `Prometheus` / `Grafana` monitoring.

---

## Featured Projects

| Project | Domain | Key Highlights & Verified Results | Core Stack |
| :--- | :--- | :--- | :--- |
| [**esp32s3-smartbin-vision**](https://github.com/Zakifirmann/esp32s3-smartbin-vision) | Embedded AI & Computer Vision | **94.72%** test acc (`0.9472` F1) · **8.1×** CPU speedup via ONNX (`2.46 ms`) · **71%** smaller INT8 (`2.48 MB`) · **27** real OV3660 captures (`84.96%` avg conf) · **13** `pytest` tests | `Python` `PyTorch` `ONNX` `FastAPI` `SQLite` `ESP32-S3` |
| [**esp32-dual-node-iot**](https://github.com/Zakifirmann/esp32-dual-node-iot) | Distributed IoT & Security | Dual-node `ESP32-S3` + `ESP32U` · **MQTT over TLS (8883)** pinned to `ISRG Root X1` · cross-device ECA rules · **HTTPS OTA** (`v1.0.0 → v1.1.0`) · offline `unittest` suite | `C++` `ESP32-S3` `MQTT/TLS` `OTA` `Django` `Python` |
| [**proxmox-ansible-docker-ha**](https://github.com/Zakifirmann/proxmox-ansible-docker-ha) | IaC, DevOps & Observability | **5 Ubuntu 24.04 VMs** provisioned via Cloud-Init · `Nginx` LB + auto-failover across 3 Docker workers · `UFW` + `DOCKER-USER` hardening · `Prometheus` + `Grafana` | `Terraform` `Ansible` `Docker` `Nginx` `Proxmox` `Grafana` |

---

### 1. [ESP32-S3 SmartBin Vision](https://github.com/Zakifirmann/esp32s3-smartbin-vision) `Public`
> End-to-end 4-class waste classification (`cardboard`, `metal`, `paper`, `plastic`) connecting real **ESP32-S3-N16R8 CAM (`OV3660`, `8 MB OPI PSRAM`)** hardware to a **FastAPI + ONNX Runtime + SQLite** backend and live monitor UI.

- **Model & Domain-Shift Engineering:** Fine-tuned `MobileNetV2` on TrashNet (`n=284` test split), achieving **95.07%** baseline accuracy (**0.9516** Macro-F1) and **94.72%** domain-shift augmented accuracy (**0.9472** Macro-F1) trained with blur, lighting jitter, and JPEG compression robustness for microcontroller lenses.
- **Deployment Optimization:** Exported to **ONNX FP32** (`8.48 MB`, **`2.46 ms`** CPU latency — **8.1× faster** than PyTorch FP32 `20.00 ms`) and **ONNX INT8** (`2.48 MB` — **71% smaller**, `1.87 ms`, `92.61%` acc).
- **Hardware-in-the-Loop Validation:** Verified across **27 live OV3660 `320×240` captures** (`84.96%` avg confidence, up to `99.96%`, `18.65 ms` avg end-to-end backend latency), with an interactive live dashboard, SQL `GROUP BY` analytics, history management, and **13 automated `pytest` tests**.

<details>
<summary><b>Click to view Live Monitor Dashboard & Real ESP32-S3-CAM Showcase</b></summary>

<p align="center">
  <img src="https://raw.githubusercontent.com/Zakifirmann/esp32s3-smartbin-vision/main/assets/live_dashboard.png" alt="ESP32-S3 SmartBin Live Monitor Dashboard" width="90%" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/Zakifirmann/esp32s3-smartbin-vision/main/assets/live_demo_showcase.png" alt="4-Class Real Hardware Showcase" width="90%" />
</p>

</details>

---

### 2. [Dual-Node ESP32 IoT Sensor & Actuator System (MQTT/TLS + OTA)](https://github.com/Zakifirmann/esp32-dual-node-iot) `Private`
> Distributed dual-microcontroller IoT telemetry, rule-driven actuation, and secure firmware lifecycle management integrated with a cloud broker.

- **Distributed Hardware Architecture:** `Node 1` (**ESP32-S3 WROOM**) samples temperature/humidity via `DHT11` and drives status LEDs + onboard `WS2812` RGB version indicators; `Node 2` (**ESP32U DevKit**) drives a `2400 Hz` `LEDC PWM` passive buzzer + status indicator.
- **Security & Cloud Sync:** Enforces `WiFiClientSecure` pinned to `ISRG Root X1` for **MQTTS (port 8883)** telemetry/desired-state sync and **HTTPS OTA** firmware upgrades (`v1.0.0 → v1.1.0` with NTP certificate checks).
- **Cross-Device Automation & Testing:** Implements local and cross-device cloud **ECA rules** alongside an offline-first Python `unittest` suite validating TLS enforcement, config checks, and JSON state transitions.

---

### 3. [Proxmox HA Web Cluster (Terraform + Ansible + Docker + Observability)](https://github.com/Zakifirmann/proxmox-ansible-docker-ha) `Public`
> Fully automated Infrastructure-as-Code pipeline provisioning a load-balanced, firewall-hardened, and monitored multi-VM Docker cluster on **Proxmox VE 9**.

- **Automated Provisioning & Roles:** `Terraform` (`bpg/proxmox`) provisions **5 Ubuntu 24.04 VMs** via Cloud-Init and auto-generates Ansible inventory across 5 modular roles (`common`, `docker`, `nginx_docker`, `loadbalancer`, `monitoring`).
- **High Availability & Hardening:** Dedicated `lb-nginx` reverse proxy performs round-robin load balancing with automatic failover across 3 containerized web workers (`nginx-alpine`), secured with `UFW` and `DOCKER-USER` firewall rules.
- **Observability & CI:** Dedicated monitoring node runs **Prometheus**, internal Blackbox HTTP probes, and **Grafana** dashboards, paired with **GitHub Actions** CI linting.

---

## Technical Stack

**AI / Machine Learning & Data**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Backend, API & Quality Assurance**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-0284C7?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

**Embedded Systems & IoT**  
![ESP32-S3](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino_Core-00979D?style=flat-square&logo=arduino&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT_TLS_(8883)-660066?style=flat-square&logo=eclipse-mosquitto&logoColor=white)

**Infrastructure & DevOps**  
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## Engineering Focus

| Edge & Sensing | Applied AI & Backend | Infra & Observability |
| :--- | :--- | :--- |
| Deterministic state machines, camera/PSRAM diagnostics, TLS pinning, and HTTPS OTA updates on ESP32-class hardware. | Domain-shift augmentation, ONNX FP32/INT8 benchmarking, FastAPI multipart services, SQL analytics, and automated tests. | Declarative VM provisioning, role-based Ansible automation, reverse-proxy failover, firewalling, and metrics dashboards. |

---

<div align="center">

Open to **AI/ML Engineering**, **Computer Vision**, and **Embedded/IoT** internship opportunities.  
Reach out at **[firmansyahmuhammadzaki@gmail.com](mailto:firmansyahmuhammadzaki@gmail.com)**

</div>
