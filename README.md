<h1 align="center">RX24 Test Results</h1>

<p align="center">
  Public test data for the <b>Vult RX24</b>, an NDAA-compliant 2.4 GHz receiver designed and built in the USA. Compatible with ExpressLRS, running <a href="https://github.com/Vult-Dynamics/ExpressLRS/tree/vult/3.5">ExpressLRS 3.5.6 (Vult fork)</a>.
</p>

<p align="center">
  <img src="assets/rx24.png" alt="Vult RX24 receiver" width="520">
</p>

<p align="center">
  <a href="https://www.vultdynamics.com/products/electronics/2-4ghz-elrs-rx-nano"><b>Product page</b></a>
  &nbsp;|&nbsp;
  <a href="https://github.com/Vult-Dynamics/ExpressLRS/tree/vult/3.5"><b>Firmware: ExpressLRS 3.5.6 (Vult fork)</b></a>
  &nbsp;|&nbsp;
  <a href="https://www.vultdynamics.com"><b>vultdynamics.com</b></a>
</p>

---

## About this repository

This is where Vult Dynamics publishes every test result for the RX24 receiver. Bench tests, flight and range tests, and certification results will all land here as they are completed, so customers, partners and retailers can see exactly how the hardware performs. Results are posted as the original signed test sheets, with a summary in this README.

## About the RX24

<p align="center">
  <img src="assets/rx24-prototype-in-hand.jpg" alt="Vult RX24 rev 1.0 prototype board" width="480">
  <br>
  <sub>A rev 1.0 prototype from the first build, the boards used in these tests. Prototype PCBs come from OSH Park in their standard purple. Production boards are black.</sub>
</p>

| | |
| --- | --- |
| Radio | Semtech SX1280, 2.4 GHz |
| MCU | ST STM32L432 |
| Firmware | Running ExpressLRS 3.5.6, [Vult fork](https://github.com/Vult-Dynamics/ExpressLRS/tree/vult/3.5) (`vult/3.5` branch) |
| Compatibility | Compatible with ExpressLRS |
| Antenna | U.FL |
| FC interface | 4 solder pads: 5V, GND, TX, RX (CRSF) |
| Board | 22 x 15 mm, 4 layers |
| Sourcing | No parts from China, Russia, Iran or North Korea, passives included. PCB fabricated and assembled in the USA |

## Published results

| Test campaign | Dates | Boards | Status | Folder |
| --- | --- | --- | --- | --- |
| Initial bench test | Dec 8 to 9, 2026 | Prototype run (B1, B2, B3) | Board 1 passed all five tests | [Bench Test Results](Bench%20Test%20Results/) |

## Initial bench test summary

### Test setup

| Item | Value |
| --- | --- |
| Radio | RadioMaster Pocket |
| TX module | Running ExpressLRS 3.5.6 ([Vult fork](https://github.com/Vult-Dynamics/ExpressLRS/tree/vult/3.5) and standard ExpressLRS) |
| Antenna | 2.4 GHz T antenna |
| Flight controller | F7 (general reference) |
| Betaflight | 2026.6.1 |
| Multimeter | Commercial Electric DMM |

### Results

| # | Test | Date | Result | Notes |
| --- | --- | --- | --- | --- |
| 1 | Pre-power short check | Dec 8 | **Pass** (B1, B2, B3) | No shorts from the 5V pad or the 3.3 V rail to GND on any board. All three boards flashed and powered on |
| 2 | Bind and telemetry | Dec 8 | **Pass** (B1) | Bound to transmitters running both the [Vult fork](https://github.com/Vult-Dynamics/ExpressLRS/tree/vult/3.5) and standard ExpressLRS 3.5.6 as soon as powered. RSSI and LQ telemetry updating |
| 3 | Bench signal at 1 m | Dec 8 | **Pass** (B1) | RSSI -25 dBm average and lowest, LQ 100% lowest, SNR 13 dB average. No disconnects |
| 4 | Every packet rate | Dec 9 | **Pass** (B1) | 100% LQ on every rate. RSSI held between -23 and -26 dBm |
| 5 | Failsafe (props off) | Dec 9 | **Pass** (B1, 10 of 10) | Failsafe hover then drop on link loss every cycle. Link recovered every time |

#### Packet rate detail (Test 4, Board 1)

| Rate | RSSI (dBm) | LQ |
| --- | --- | --- |
| 50 Hz LoRa | -24 | 100% |
| 150 Hz LoRa | -24 | 100% |
| 250 Hz LoRa | -24 | 100% |
| 500 Hz LoRa | -26 | 100% |
| F500 FLRC | -25 | 100% |
| F1000 FLRC | -25 | 100% |

> Boards 2 and 3 have completed Test 1. Their Tests 2 to 5, and the side-by-side comparison against a reference receiver, will be added to this repository when complete.

### Test sheets

| File | Contents |
| --- | --- |
| [scenario-page-1.jpg](Bench%20Test%20Results/scenario-page-1.jpg) | Test procedures for Tests 1 to 3 |
| [scenario-page-2.jpg](Bench%20Test%20Results/scenario-page-2.jpg) | Test procedures for Tests 4 and 5 |
| [test-results-page-1.jpg](Bench%20Test%20Results/test-results-page-1.jpg) | Test setup and Test 1, pre-power short check |
| [test-results-page-2.jpg](Bench%20Test%20Results/test-results-page-2.jpg) | Test 2, bind and telemetry. Test 3, bench signal vs reference |
| [test-results-page-3.jpg](Bench%20Test%20Results/test-results-page-3.jpg) | Test 4, every packet rate |
| [test-results-page-4.jpg](Bench%20Test%20Results/test-results-page-4.jpg) | Test 5, failsafe |

## Repository layout

```
RX24-Test-Results/
├── README.md
├── assets/                  Images used in this README
└── Bench Test Results/      Initial bench test sheets (Dec 2026)
```

New test campaigns get their own folder at the top level.

---

<p align="center">
  <b>Vult Dynamics LLC</b> &nbsp;|&nbsp; Winston-Salem, NC &nbsp;|&nbsp; <a href="https://www.vultdynamics.com">www.vultdynamics.com</a> &nbsp;|&nbsp; <a href="mailto:info@vultdynamics.com">info@vultdynamics.com</a>
</p>
