IATV2 Colorimeter Cloud

Cloud platform for the IATV2 portable RGB colorimeter – Institute of Advanced Technology (IAT), Vietnam Academy of Science and Technology (VAST).

IATV2 handheld meters (ESP32 + TCS34725 colour sensor) measure colour-developed water samples and stream raw RGB readings over Wi-Fi/MQTT to a private server. The server filters the data and predicts analyte concentrations with pre-trained calibration models:

Device	Analytes	Model
IATV2-2	Ammonium (NH₄⁺), Nitrite (NO₂⁻)	Machine-learning-assisted Dual-Regime Calibration (DRC)
IATV2-4	Ampicillin (AuNP–aptamer sensor)	Multivariate Linear Regression (MLR) on G/R, B/G, B/R

Results are pushed in near-real time to a Node.js web app and a Flutter Android app; both can export session data as CSV and convert it to .xlsx through a dedicated Python CSV-to-XLSX backend. An offline Windows app exports data straight to .xlsx over a mini-USB cable when no network is available.

Architecture

Architecture
IATV2 meter (ESP32) ──Wi-Fi/MQTT──► Internet ──► DC firewall/router (static IP, DDNS: iat.ddns.net)
                                                     │
                                              Core L3 switch (802.1Q)
                                    ┌────────────────┴────────────────┐
                              VLAN HPC (isolated)             VLAN IoT-Cloud – physical Linux server
                                                               ├─ Nginx reverse proxy (HTTPS/WSS)
                                                               ├─ MQTT broker
                                                               ├─ Python API  (filtering, DRC, MLR)
                                                               ├─ Python backend (CSV → XLSX)
                                                               ├─ Node.js backend (REST/WebSocket, web app)
                                                               └─ Database (+ NAS backup)
                                                                         │
                                                     Web app (Node.js) · Android app (Flutter)

Offline: IATV2 meter ──mini USB──► Windows app ──► .xlsx

The cloud stack runs on its own VLAN, in parallel with but fully isolated from an HPC cluster in the same data centre. Only HTTPS (Nginx) and MQTT (broker) are exposed through the firewall.

Design principle – thin device, smart server: the meter only acquires and publishes raw signals; all calibration logic lives on the server. One firmware serves every meter, models are updated remotely without touching hardware, and the algorithms stay off the device.

Repository layout
app-android/	Flutter source of the HP3.2-ICT Android app
app-windows/	Offline Windows USB reader and XLSX exporter

Model training and validation code: nthoangvast/dual-regime-calibration-model and nthoangvast/MLR-approach-predict-Ampicilin-

Citation

If you use this platform, please cite:
Phan, M.-V.; Nguyen, L.-K.-T.; Pham, Q.-N.; Nguyen, T.-T.; Do, M.-H.; Nguyen, D.-Q.; Pham, M.-T.; Nguyen, T.-H.; Nguyen, T.-N.-Q.; Hoang, T.-K.-D.; Nguyen, T.-D. A New Portable Colorimetric Sensing Device Prototype Using Machine-Learning-Assisted Dual-Regime Calibration Model for Cloud-Integrated Monitoring of Environmental Water Contaminants. Anal. Chem. 2026, 98, 18091–18107. https://doi.org/10.1021/acs.analchem.6c01885

For the ampicillin (MLR) model:
Cao, T. D.; et al. Colorimetric detection of ampicillin using a gold nanoparticle–aptamer sensor: Integrating portable readout and smartphone-based online machine learning. J. Environ. Chem. Eng. 2026, 14 (1), 120935.
