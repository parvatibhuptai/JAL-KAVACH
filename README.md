# Project JAL-KAVACH: Predictive WASH Management Platform - built for iit kgp kshitij 2026 wash innovation challenge finals

**JAL-KAVACH** is an integrated IoT and predictive UI platform designed to proactively manage Water, Sanitation, and Hygiene (WASH) systems in rural and semi-urban communities. By replacing expensive, reactive chemical testing with data-driven predictive modeling, it offers a scalable, low-cost solution to critical public health and water scarcity issues.

🔗 **[View the Interactive Figma Prototype Here](https://www.figma.com/proto/HFpJyfQSN45t1hVcvLF0cy/JAL-KAVACH?node-id=88-16&t=6C4CCfOKwveWgQHn-1)**

## The Problem
Rural WASH systems face three major gaps:
1.  **Contamination Lag:** Intermittent water supply causes pressure drops and vacuum conditions, pulling sewage into drinking lines (back-siphonage). Contamination is usually only detected *after* consumption causes illness.
2.  **Aquifer Blind-Spot:** Unmonitored groundwater extraction leads to over-pumping, sudden well failures, and long-term scarcity.
3.  **Sanitation Stagnation:** Fixed cleaning schedules for public facilities ignore real-time usage, leading to poor hygiene during high-traffic periods and wasted manpower during low-use times.

## The Solution: Core Technical Features
JAL-KAVACH utilizes physics-based inference and proxy data to generate actionable public health insights[cite: 22].

### 1. Contamination Radar (Non-Invasive Early Warning System)
*   **How it Works:** Low-cost IoT pressure transducers are installed at critical "Sentinel Nodes" in the distribution network. The system continuously monitors pressure gradients and transient vacuum patterns indicative of back-siphonage.
*   **Predictive Logic:** Live sensor data is compared against safe hydraulic envelopes generated via EPANET simulations. 
*   **Public Health Action:** Rather than reporting raw data, the UI displays a real-time geospatial map highlighting at-risk zones, allowing authorities to issue preemptive "boil water" alerts *before* consumption occurs.

### 2. Source Health Monitor (Water Conservation Engine)
*   **How it Works:** Replaces expensive flow meters with a "Sentinel Well" strategy (1 well per ~5 sq km) to capture regional aquifer trends.
*   **Proxy Modeling:** Uses agricultural pump electricity runtimes as a proxy to estimate total groundwater extraction (`Total Extracted = Pump Capacity * Runtime`).
*   **Conservation Action:** Compares extraction estimates against rainfall-based recharge models. Health is visualized as an intuitive "Water Battery" on the dashboard. If extraction exceeds recharge, the system activates "Community Rationing Mode" to suggest restricted pumping windows.

## 🔮 Future Scope
*   **Smart Sanitation:** Integrating MQ-135 odor sensors in public toilets to trigger condition-based cleaning alerts rather than fixed schedules.
*   **Equity Distribution Engine:** Utilizing a blockchain-based water ledger to regulate upstream over-consumption and ensure fair distribution to tail-end users during scarcity.
*   **IOT Sensors:** A work in progress for wells.
