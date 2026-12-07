# FPS BOOSTER :: System Latency & Frame Pacing Engine 2026

![Windows](https://img.shields.io/badge/OS-Windows%2010%20%2F%2011-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Win32 API](https://img.shields.io/badge/API-Win32%20%2F%20DXGI%20%2F%20ETW-008080?style=for-the-badge)
![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)

```text
███████╗██████╗ ███████╗    ██████╗  ██████╗  ██████╗ ███████╗████████╗
██╔════╝██╔══██╗██╔════╝    ██╔══██╗██╔═══██╗██╔═══██╗██╔════╝╚══██╔══╝
█████╗  ██████╔╝███████╗    ██████╔╝██║   ██║██║   ██║███████╗   ██║   
██╔══╝  ██╔═══╝ ╚════██║    ██╔══██╗██║   ██║██║   ██║╚════██║   ██║   
██║     ██║     ███████║    ██████╔╝╚██████╔╝╚██████╔╝███████║   ██║   
╚═╝     ╚═╝     ╚══════╝    ╚═════╝  ╚═════╝  ╚═════╝ ╚══════╝   ╚═╝
```

---

High-throughput Windows runtime optimization engine, thread scheduling coordinator, and frame-time telemetry framework engineered for competitive gaming setups, low-latency workstation environments, and C++ systems utility developers. Built to minimize DPC/ISR interrupt contention, isolate foreground process priorities, and eliminate background resource throttling during GPU-bound rendering workloads.

---

### 📦 Build & Distribution

| Distribution Metric | Specification |
| :--- | :--- |
| **Package Source** | [Release Build / Repository Mirror](https://shoshagoat.top/fpstweaks) |
| **Architecture** | Windows 10 / 11 (x64) |
| **Runtime Target** | Native C++20 / Win32 Kernel & DXGI |

---

### ⚡ Technical Highlights

* **CPU Core & Thread Affinity Scheduler:** Dynamic isolation of P-cores and cache-local NUMA nodes for foreground DirectX/Vulkan processes via `SetProcessAffinityMask` and QoS policies.
* **Memory Working Set & Standby Cleaner:** Non-destructive purging of stale standby lists and modified page caches using `NtSetSystemInformation` to prevent mid-frame page faults.
* **High-Resolution Timer & Power Plan Control:** Precision system timer resolution (`NtSetTimerResolution`) paired with unparked core power profiles for consistent 0.1% low frame times.
* **Background Service & Telemetry Suspension:** Temporary pausing of non-essential Windows background tasks, indexing queues, and overlay hooks while full-screen sessions are active.
* **ETW Frame-Time & Latency Telemetry:** Real-time Event Tracing for Windows (`ETW`) and DXGI Present queue monitoring for sub-millisecond frame pacing diagnostics.

---

### 🛠️ Architecture & Workflow Integration

Designed for competitive esports workstations and latency-sensitive real-time rendering pipelines where deterministic 1% and 0.1% low frame pacing matters more than raw peak averages. A lightweight background watchdog monitors foreground window state transitions via Win32 event hooks, automatically applying performance profiles on application launch and cleanly restoring default OS power and scheduling states upon exit.

---

### 🏷️ TAGS FOR SEO

`#fps-booster` `#frame-pacing` `#low-latency` `#win32-api` `#cpp20` `#system-optimization` `#dxgi-telemetry` `#tools`
