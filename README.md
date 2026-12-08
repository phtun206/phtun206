<div align="center">
  <img src="assets/hero-banner.svg" alt="Phạm Anh Tuấn — Embedded Systems, Control & Automation Engineer" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/phtun206?tab=repositories">
    <img src="https://img.shields.io/badge/PORTFOLIO-ALL_REPOSITORIES-D4AF37?style=flat-square&labelColor=0B1221&logo=github&logoColor=F8FAFC" alt="GitHub Repositories" />
  </a>
  <a href="https://github.com/phtun206/uav-air-quality-monitoring-drone">
    <img src="https://img.shields.io/badge/FLAGSHIP_01-UAV_LORA_TELEMETRY-38BDF8?style=flat-square&labelColor=0B1221" alt="UAV LoRa Air Quality Monitoring" />
  </a>
  <a href="https://github.com/phtun206/indoor-air-quality-monitoring-system">
    <img src="https://img.shields.io/badge/FLAGSHIP_02-STM32_AIRGUARD-10B981?style=flat-square&labelColor=0B1221" alt="Indoor Air Quality Monitoring" />
  </a>
  <a href="#05--connect">
    <img src="https://img.shields.io/badge/LOCATION-HO_CHI_MINH_CITY%2C_VN-94A3B8?style=flat-square&labelColor=0B1221" alt="Ho Chi Minh City, Vietnam" />
  </a>
</p>

---

### 01 · Engineering Overview · Giới thiệu

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>English</strong><br/><br/>
      I am <strong>Phạm Anh Tuấn</strong>, a <strong>Control &amp; Automation Engineering</strong> undergraduate at <strong>PTIT HCMC</strong> focused on building reliable, field-tested electromechanical and IoT systems from scratch.<br/><br/>
      My work spans <strong>bare-metal STM32 &amp; ESP32 firmware</strong>, <strong>Sub-GHz LoRa RF telemetry protocols</strong>, <strong>semiconductor gas sensor calibration</strong>, <strong>EMI-isolated multi-tier hardware</strong>, and real-time desktop/cloud monitoring tools.
    </td>
    <td width="50%" valign="top">
      <strong>Tiếng Việt</strong><br/><br/>
      Tôi là <strong>Phạm Anh Tuấn</strong>, sinh viên ngành <strong>Kỹ thuật Điều khiển &amp; Tự động hóa</strong> tại <strong>Học viện Công nghệ Bưu chính Viễn thông (PTIT TP.HCM)</strong>, định hướng nghiên cứu và chế tạo hệ thống nhúng – điều khiển hoạt động ổn định ngoài thực tế.<br/><br/>
      Trọng tâm kỹ thuật của tôi gồm <strong>lập trình vi điều khiển STM32 &amp; ESP32</strong>, <strong>truyền thông vô tuyến tầm xa LoRa 433 MHz</strong>, <strong>hiệu chuẩn cảm biến khí bán dẫn</strong>, <strong>thiết kế phần cứng cách ly nhiễu EMI</strong> và phần mềm giám sát thời gian thực.
    </td>
  </tr>
</table>

<div align="center">
  <img src="assets/capabilities-strip.svg" alt="Core Engineering Capabilities" width="100%" />
</div>

---

### 02 · Featured Hardware & IoT Projects · Dự án Tiêu biểu

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">
        <a href="https://github.com/phtun206/uav-air-quality-monitoring-drone">
          Autonomous UAV &amp; LoRa Air Quality Monitoring
        </a>
      </h4>
      <p align="center">
        <a href="https://github.com/phtun206/uav-air-quality-monitoring-drone">
          <img src="https://raw.githubusercontent.com/phtun206/uav-air-quality-monitoring-drone/main/docs/images/drone-prototype-real.png" alt="Quadcopter F450 Two-Tier UAV Prototype" height="235" />
        </a>
      </p>
      <p>
        <strong>PTIT Student Research (<code>12-SV-2026-ĐT02</code>)</strong> — Decoupled two-tier <strong>Quadcopter F450</strong> integrating <code>ArduCopter V4.7.0</code> (SpeedyBee F405) with an EMI-isolated <strong>ESP32</strong> sensing &amp; <strong>LoRa 433 MHz</strong> telemetry deck.
      </p>
      <p>
        <em>Hệ thống UAV Quadcopter F450 kiến trúc 2 tầng cách ly EMI, quan trắc 5 chỉ số khí bù nhiệt–ẩm phi tuyến và truyền tin nhị phân LoRa tầm xa về Trạm mặt đất &amp; ThingSpeak Cloud.</em>
      </p>
      <ul>
        <li><strong>My Ownership:</strong> MQ-135 (<code>SnO₂</code>) calibration model, LoRa SX1278 helical RF link &amp; packed <strong>32-byte <code>CRC-16 CCITT</code></strong> binary protocol.</li>
        <li><strong>Field Metrics:</strong> <code>1.2 km</code> (<code>PER 2.4%</code>) → <code>1.5 km</code> range · <code>AUW 1.25 kg</code> · <code>12–14 min</code> hover · <code>0</code> brownouts.</li>
        <li><strong>Artifacts:</strong> <code>arducopter_with_bl.hex</code>, SolidWorks 3D <code>.STL</code> enclosure &amp; <a href="https://github.com/phtun206/uav-air-quality-monitoring-drone/blob/main/docs/media/drone-flight-demo.mp4">outdoor flight demo (MP4)</a>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">
        <a href="https://github.com/phtun206/indoor-air-quality-monitoring-system">
          Smart Indoor Air Quality Monitor (AirGuard)
        </a>
      </h4>
      <p align="center">
        <a href="https://github.com/phtun206/indoor-air-quality-monitoring-system">
          <img src="https://raw.githubusercontent.com/phtun206/indoor-air-quality-monitoring-system/main/docs/images/hardware-prototype.jpg" alt="AirGuard STM32 ESP32 Hardware Prototype" height="235" />
        </a>
      </p>
      <p>
        <strong>End-to-End Embedded &amp; IoT Platform</strong> — Combines bare-metal <strong>STM32F103C8T6 HAL C</strong> sensor acquisition, a non-blocking <strong>ESP32 WiFi/MQTT</strong> failsafe alarm gateway, and an <strong>Electron / Web</strong> live dashboard.
      </p>
      <p>
        <em>Hệ thống đo, hiển thị OLED tại chỗ, cảnh báo còi Relay phần cứng 3 cấp độ và giám sát/điều khiển từ xa qua Internet MQTT (WSS) &amp; ứng dụng Windows Desktop.</em>
      </p>
      <ul>
        <li><strong>STM32 HAL C:</strong> Exact <code>1 µs TIM2</code> DHT11 driver, 15s dynamic MQ-135 <code>R0</code> auto-calibration &amp; brownout-resilient Soft-I2C SSD1306 OLED.</li>
        <li><strong>Failsafe IoT:</strong> Async <code>PubSubClient</code> reconnect + local <code>GPIO25</code> opto-isolated 5V Relay &amp; SFM-27 buzzer independent of WiFi outages.</li>
        <li><strong>Desktop UI:</strong> 4-quadrant Web &amp; Electron <code>.exe</code> with MQTT WSS, USB Web Serial &amp; 1-click CSV export.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 03 · Technical Stack · Năng lực Công nghệ

| Domain · Lĩnh vực | Technologies & Tools · Công nghệ & Công cụ |
| :--- | :--- |
| **MCU & Embedded** | ![STM32](https://img.shields.io/badge/STM32_HAL_C-0B1221?style=flat-square&logo=stmicroelectronics&logoColor=38BDF8) ![ESP32](https://img.shields.io/badge/ESP32_FreeRTOS-0B1221?style=flat-square&logo=espressif&logoColor=D4AF37) ![C](https://img.shields.io/badge/C_%2F_C%2B%2B-0B1221?style=flat-square&logo=cplusplus&logoColor=E2E8F0) ![Arduino](https://img.shields.io/badge/Arduino_%2F_PlatformIO-0B1221?style=flat-square&logo=platformio&logoColor=D4AF37) |
| **Wireless & Telemetry** | ![LoRa](https://img.shields.io/badge/LoRa_SX1278_433MHz-0B1221?style=flat-square&logoColor=38BDF8) ![MQTT](https://img.shields.io/badge/MQTT_over_WSS-0B1221?style=flat-square&logo=eclipse-mosquitto&logoColor=38BDF8) ![Protocols](https://img.shields.io/badge/SPI_%7C_I2C_%7C_UART_%7C_DShot600-0B1221?style=flat-square&logoColor=E2E8F0) ![CRC16](https://img.shields.io/badge/Binary_CRC--16_CCITT-0B1221?style=flat-square&logoColor=D4AF37) |
| **Control, UAV & CAD** | ![ArduPilot](https://img.shields.io/badge/ArduPilot_Cascaded_PID-0B1221?style=flat-square&logoColor=D4AF37) ![MATLAB](https://img.shields.io/badge/MATLAB_%2F_Simulink-0B1221?style=flat-square&logoColor=38BDF8) ![SolidWorks](https://img.shields.io/badge/SolidWorks_3D_CAD-0B1221?style=flat-square&logoColor=E2E8F0) ![Power](https://img.shields.io/badge/Power_Electronics_%26_EMI_Design-0B1221?style=flat-square&logoColor=D4AF37) |
| **Software & Verification** | ![Python](https://img.shields.io/badge/Python_Automation_%26_QA-0B1221?style=flat-square&logo=python&logoColor=38BDF8) ![JavaScript](https://img.shields.io/badge/JavaScript_%2F_Web_Serial-0B1221?style=flat-square&logo=javascript&logoColor=D4AF37) ![Electron](https://img.shields.io/badge/Electron_Desktop-0B1221?style=flat-square&logo=electron&logoColor=38BDF8) ![Git](https://img.shields.io/badge/Git_%26_GitHub_CLI-0B1221?style=flat-square&logo=git&logoColor=E2E8F0) |

---

### 04 · Academic & Research Background · Học vấn & Nghiên cứu

- **Posts and Telecommunications Institute of Technology — Ho Chi Minh City (PTIT HCMC)** *(2024 – 2029)*  
  B.Eng. in **Control and Automation Engineering** (*Kỹ thuật Điều khiển và Tự động hóa — Khoa Kỹ thuật Điện tử 2*).
- **Student Scientific Research (`12-SV-2026-ĐT02`) — Core Embedded & RF Member** *(2026)*  
  *Research on Drone Control and Air Quality Monitoring* — Designed the MQ-135 `SnO₂` gas sensing calibration pipeline and 433 MHz LoRa 32-byte binary telemetry architecture.

---

### 05 · Connect · Kết nối

<p align="left">
  <a href="https://github.com/phtun206">
    <img src="https://img.shields.io/badge/GitHub-@phtun206-0B1221?style=for-the-badge&logo=github&logoColor=D4AF37" alt="GitHub" />
  </a>
  <a href="https://github.com/phtun206/uav-air-quality-monitoring-drone">
    <img src="https://img.shields.io/badge/UAV_Research_Project-Explore-0B1221?style=for-the-badge&logo=blueprint&logoColor=38BDF8" alt="UAV Research Project" />
  </a>
  <a href="https://github.com/phtun206/indoor-air-quality-monitoring-system">
    <img src="https://img.shields.io/badge/AirGuard_STM32_IoT-Explore-0B1221?style=for-the-badge&logo=stmicroelectronics&logoColor=10B981" alt="AirGuard STM32 Project" />
  </a>
  <!-- Để thêm Email hoặc LinkedIn cá nhân, bỏ comment 2 dòng dưới và thay link thật của bạn:
  <a href="mailto:your.email@example.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-0B1221?style=for-the-badge&logo=gmail&logoColor=D4AF37" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/your-profile">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0B1221?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" />
  </a>
  -->
</p>

<br/>

<div align="center">
  <img src="assets/footer-signature.svg" alt="Precision in firmware. Discipline in hardware." width="100%" />
</div>
