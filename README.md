# ESP8266 Cyclic PWM & Countdown Controller

A standalone Wi-Fi Access Point web controller for ESP8266 that pairs cyclic ON/OFF motor timing with soft-start PWM speed control and automatic adapter/battery switching power.

## Overview

Starting a DC motor—such as a 12V 7A motor driven through a MOSFET—directly at full duty cycle creates high startup current spikes and mechanical shock, simple timer modules lack an easy browser interface for adjusting countdowns and duty cycles on the fly, and power drops can interrupt continuous cyclic runs. This project turns an ESP8266 into a self-hosted Wi-Fi controller (`xxx.xxx.x.x`) with a dedicated countdown view and settings page, backed by a dual switching power supply that runs from the adapter, charges the battery while adapter power is present, and switches to battery backup when adapter power goes off.

Originally prototyped on a breadboard and moved to a zero-PCB assembly, it is built for hardware makers, bench testers, and technicians working on cyclic motor or actuator setups who want fast browser-based control without external routers or cloud dependencies.

## Screenshots & Hardware Preview

| Countdown & Soft-Start Ramp | Running State | PWM & Timer Settings |
| :---: | :---: | :---: |
| ![Ramping up PWM during soft-start pickup](pickup-ramp.jpeg) | ![Motor running at target PWM](motor-on.jpeg) | ![Settings page for PWM, pickup, and ON/OFF times](settings-ui.jpeg) |

### Hardware Progression: Breadboard to Zero-PCB

| Breadboard Prototype (Old) | Zero-PCB Build (Updated) |
| :---: | :---: |
| ![Initial breadboard prototype wiring](breadboard-setup.jpeg) | ![Updated zero-PCB hardware assembly with dual switching power](hardware-setup.jpeg) |

## Key Features

- **Standalone Wi-Fi AP with Static IP:** Hosts its own `ESP8266_Timer_PWM` access point at `xxx.xxx.x.x` so phones or laptops can connect directly.
- **Live Cyclic Countdown & Phase Tracking:** Alternates continuously between ON and OFF countdown phases in seconds or minutes with real-time status badges.
- **White UP & DOWN Countdown Controls:** Adjust the active remaining countdown directly from the main control page alongside **START** and **STOP** buttons.
- **Soft-Start PWM Pickup Ramp:** Ramps duty cycle smoothly from `0%` to the configured target PWM speed over a set pickup duration to reduce inrush current.
- **Dual Switching Power with Auto Battery Backup & Charging:** Runs from the adapter when available, charges the battery while adapter power is on, and switches to battery backup when the adapter supply turns off.
- **Two-Page Browser Interface:** Separates live timer operation (`/`) from PWM speed, pickup ramp, and ON/OFF timer configuration (`/settings`).

## Tech Stack

- **Microcontroller:** ESP8266 (NodeMCU)
- **Firmware & Libraries:** C++ / Arduino framework, `ESP8266WiFi`, `ESP8266WebServer`
- **Hardware & Power:** Zero-PCB assembly (evolved from breadboard prototype), 10-bit PWM (`0–1023` duty range, `1 kHz` default frequency) on `GPIO` for MOSFET / motor driver stage, and dual switching adapter/battery backup with charging
- **Web UI:** Embedded HTML5, CSS3, and vanilla JavaScript served from `PROGMEM`
