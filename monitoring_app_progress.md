# Monitoring App Progress: Early Water Detection Sensor

Team VoltTech | Group 3 | Class A6A | EEE630 Integrated Design Project
Hardware: Raspberry Pi 3 B+, rain drop sensor, SW-420 vibration sensor, DHT11, LEDs, buzzer

---

## 1. What was requested

An app for the monitoring system that:

- shows the DHT11 readings (humidity and temperature)
- detects vibration and detects water
- gives notifications when water or vibration is detected
- gives a warning alarm

---

## 2. What was built

Two programs were produced. Both use the same state logic as the project flowchart.

| State | Condition | Output |
|---|---|---|
| Green: Normal | No water, no vibration, humidity at or below the threshold | Green LED on, buzzer off |
| Yellow: Alert | Humidity above the threshold, with no water or vibration | Yellow LED on, buzzer off |
| Red: Warning | Water or vibration detected | Red LED and buzzer on |

### 2.1 Local web dashboard (`leak_monitor/app.py`)

A Flask app that runs on the Raspberry Pi and is opened on a phone or laptop at `http://<pi-ip-address>:5000` (same Wi-Fi network).

- Live readings: humidity with a threshold marker, temperature, water (Dry or Water detected), vibration (Still or Vibration detected)
- Status banner that changes between green, yellow and red
- Alarm sound in the page while the state is red (the user presses "Turn on alarm sound" once)
- Browser notification and phone vibration on yellow and red (needs a secure page, see limits)
- Event log with date and time
- Optional Telegram message on yellow and red (set `TELEGRAM_TOKEN` and `TELEGRAM_CHAT_ID`)
- Simulation mode (`SIMULATE=1`) to test without sensors, with `/api/sim?water=1` style controls
- Drives the real LEDs and buzzer through gpiozero
- Files: `app.py`, `requirements.txt`

### 2.2 Blynk monitoring script (`blynk_monitor.py`)

Built on the team's own working Blynk test code, with the project logic added.

- A separate hardware thread reads the sensors every second and drives the LEDs and buzzer, so the local alarm keeps working if Wi-Fi or Blynk fails
- Sends values to Blynk every 2 seconds
- Sends a push notification event only when the state changes
- Token is read from the `BLYNK_AUTH_TOKEN` environment variable, not written in the file

Blynk datastreams:

| Pin | Meaning |
|---|---|
| V2 | Temperature |
| V3 | Humidity |
| V4 | Vibration (0 or 1) |
| V5 | Water (0 or 1) |
| V6 | State (0 green, 1 yellow, 2 red) |
| V7 | Message (text) |

Blynk events to create in the template (the codes must match exactly): `water_leak`, `vibration_detected`, `high_humidity`.

---

## 3. Testing done so far

| Test | Method | Result |
|---|---|---|
| Dashboard state logic | Simulation mode: normal, humidity 80%, water, vibration only, back to normal | Correct state and event log each time |
| Dashboard page | Served the page and took a phone-sized screenshot in the red state | Layout correct |
| Blynk script logic | Stand-in modules for the GPIO, DHT11 and Blynk libraries | `decide()` correct for all cases, outputs correct for each state, correct events sent |
| Real sensors on the Pi | Not tested yet | Pending |
| Real Blynk connection with the new script | Not tested yet | Pending |

---

## 4. Review of the team's original Blynk test code

The original code reads the DHT11, vibration and water sensors and sends them to Blynk, and it worked in a Blynk test. Differences from the project design:

| Original test code | Project design |
|---|---|
| LEDs switched by hand from the app (V0, V1) | State chosen automatically (green, yellow, red) |
| No buzzer and no humidity threshold | Red turns the buzzer on, humidity above a threshold gives yellow |
| No push notifications (`log_event` not used) | Notification on yellow and red |
| Water on GPIO27, vibration on GPIO17, LEDs on GPIO18 and 19 | PCB uses GPIO17 rain, GPIO22 SW-420, GPIO18 buzzer, GPIO5, 6, 13 LEDs |
| Checks every 2 seconds | Report says about 1 second |
| Alarm and Blynk in one loop | Alarm must work without Wi-Fi |
| Main loop with no sleep (uses all of the CPU) | Short sleep added |

---

## 5. Pin plan used by both programs

| Function | GPIO |
|---|---|
| Rain drop sensor (digital output) | GPIO17 |
| SW-420 vibration sensor (digital output) | GPIO22 |
| DHT11 data | GPIO4 |
| Buzzer (through transistor) | GPIO18 |
| Green, yellow, red LEDs | GPIO5, GPIO6, GPIO13 |

---

## 6. Known limits and things to check

1. **Blynk token exposed.** The auth token was pasted into the chat. Reset it in the Blynk console and do not share it again.
2. **Browser notifications** work only on secure pages (https or localhost). On a phone over the lab Wi-Fi, the dashboard shows the banner and sound, but not the browser pop-up. Use Telegram for phone push alerts, or Blynk.
3. **Alarm sound** in the dashboard needs the page open and one button press. The buzzer on the board works without the page.
4. **Dashboard is local only.** It works on the same Wi-Fi as the Pi. Blynk covers remote access.
5. **Sensor logic levels.** Both programs treat the rain and SW-420 outputs as active HIGH, as in the team's test. If a module works the other way round, change `WATER_ACTIVE` and `VIBRATION_ACTIVE_HIGH` (or `WATER_ACTIVE_LOW`) at the top of the file.
6. **Humidity threshold** is set to 70% in both programs. Replace it with a value measured in the laboratory.
7. **Wi-Fi claim in the report** (the local alarm keeps working without Wi-Fi) must be tested on the real hardware by turning Wi-Fi off during a leak test.
8. **Report consistency.** The report names Blynk as the monitoring platform. If the dashboard becomes the main app, the block diagram, flowchart and Methodology text must be updated.

---

## 7. Next steps

- [ ] Reset the Blynk token and set it with `export BLYNK_AUTH_TOKEN="..."`
- [ ] Add datastreams V6 and V7 and the three events to the Blynk template
- [ ] Run `blynk_monitor.py` on the Pi with the real sensors and check each state
- [ ] Check the pins match the breadboard or PCB wiring
- [ ] Set the humidity threshold from a lab measurement
- [ ] Test the local alarm with Wi-Fi switched off
- [ ] Run the verification tests (response time, notification delay, accuracy, false alarms)
- [ ] Decide whether the dashboard stays as an extra or replaces Blynk, then update the report

---

## 8. How to run

**Dashboard (on the Pi)**

```bash
sudo apt install libgpiod2 python3-pip
pip install -r requirements.txt        # add --break-system-packages if pip refuses
python3 app.py                         # then open http://<pi-ip-address>:5000
```

Test without sensors: `SIMULATE=1 python3 app.py`, then open `/api/sim?water=1` to fake a leak.

**Blynk script (on the Pi)**

```bash
export BLYNK_AUTH_TOKEN="your-new-token"
python3 blynk_monitor.py
```
