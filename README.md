# ESP8266 Cyclic PWM & Countdown Controller

A standalone Wi-Fi Access Point web controller for ESP8266 that pairs cyclic ON/OFF motor timing with soft-start PWM speed control.

## Overview

Starting a DC motor—such as a 12V 7A motor driven through a MOSFET—directly at full duty cycle creates high startup current spikes and mechanical shock, while simple timer modules lack an easy browser interface for adjusting countdowns and duty cycles on the fly. This project turns an ESP8266 into a self-hosted Wi-Fi controller (`xxx.xxx.x.xxx`) with a dedicated countdown view and settings page.

It is built for hardware makers, bench testers, and technicians working on cyclic motor or actuator setups who want fast browser-based control without external routers or cloud dependencies.

## Screenshots & Hardware Preview

| Countdown & Soft-Start Ramp | Running State | PWM & Timer Settings |
| :---: | :---: | :---: |
| ![Ramping up PWM during soft-start pickup](pickup-ramp.jpeg) 
| ![Motor running at target PWM](motor-on.jpeg) 
| ![Settings page for PWM, pickup, and ON/OFF times](settings-ui.jpeg) |

### Hardware Setup
![ESP8266 and 12V MOSFET motor driver hardware wiring](hardware-setup.jpeg)

## Key Features

* **Standalone Wi-Fi AP with Static IP:** Hosts its own `ESP8266_Timer_PWM` access point at `xxx.xxx.x.xxx` so phones or laptops can connect directly.
* **Live Cyclic Countdown & Phase Tracking:** Alternates continuously between ON and OFF countdown phases in seconds or minutes with real-time status badges.
* **White UP & DOWN Countdown Controls:** Adjust the active remaining countdown directly from the main control page alongside **START** and **STOP** buttons.
* **Soft-Start PWM Pickup Ramp:** Ramps duty cycle smoothly from `0%` to the configured target PWM speed over a set pickup duration to reduce inrush current.
* **Two-Page Browser Interface:** Separates live timer operation (`/`) from PWM speed, pickup ramp, and ON/OFF timer configuration (`/settings`).

## Tech Stack

* **Microcontroller:** ESP8266 (NodeMCU / Wemos D1 Mini / Generic ESP8266)
* **Firmware & Libraries:** C++ / Arduino framework, `ESP8266WiFi`, `ESP8266WebServer`
* **Hardware Output:** 10-bit PWM (`0–1023` duty range, `1 kHz` default frequency) on `GPIO`  for MOSFET / motor driver stage
* **Web UI:** Embedded HTML5, CSS3, and vanilla JavaScript served from `PROGMEM`
