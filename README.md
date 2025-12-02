# Energy‑Efficient Cryptographic Protocol (EECP) – Demo Frontend

## Overview
This repository contains a simple, browser‑based frontend that demonstrates the proposed Energy‑Efficient Cryptographic Protocol (EECP) for cloud and remote‑work environments. [attached_file:1]  
The UI lets users simulate context‑aware security decisions and see how EECP adapts cryptographic profiles to balance security and energy efficiency. [attached_file:1][attached_image:1]

## Features
- Data sensitivity selection: Critical, Sensitive, Standard (three‑tier classification used in EECP). [attached_file:1]  
- Automatic Threat Index calculation from:
  - Network source (Internal / VPN / Public),
  - User authentication status,
  - User reputation,
  - Recent security alerts. [attached_file:1][attached_image:1]  
- Adaptive profile selection:
  - High Security, Balanced, or Efficiency profile based on data class and Threat Index. [attached_file:1]  
- Detailed crypto parameters:
  - Asymmetric algorithm (ECC / RSA key sizes),
  - Symmetric cipher (AES‑128/256‑GCM),
  - Key‑exchange (ECDHE),
  - Hash function (SHA‑256 / SHA‑384),
  - Session duration. [attached_file:1]  
- Visual feedback:
  - Color‑coded Threat Index bar,
  - Badges showing expected energy reduction and latency improvements derived from EECP results. [attached_file:1][attached_image:1]

## How to Run
1. Clone or download this repository.  
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, etc.).  
3. Choose:
   - Data sensitivity,  
   - Network source,  
   - Authentication status,  
   - User reputation,  
   - Security alerts.  
4. Click **Compute Threat Index & Profile** to see the selected profile, cryptographic parameters, and energy/latency insights. [attached_file:1]

No backend, database, or build step is required; everything runs on the client side using HTML, CSS, and JavaScript. [attached_file:1]

## Relation to the Paper
This frontend is a proof‑of‑concept implementation of the EECP model described in the paper **“Energy‑Efficient Cryptographic Protocol for Cloud and Remote Work.”** [attached_file:1]  
It visualizes the data classification layer, Threat Assessment Module, and Adaptive Cryptographic Selector, and reflects the experimentally measured energy and latency improvements over a traditional RSA‑2048 + AES‑256 baseline. [attached_file:1]


