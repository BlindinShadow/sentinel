# Sentinel

**Capstone (Project 7 of 7)** of my [embedded systems roadmap](https://github.com/BlindinShadow/embedded) — a product-grade smart environmental monitoring node that integrates everything from the six preceding projects.

## Architecture

```
                    ┌──────────────── Sentinel Node ────────────────┐
  BME280 ──I2C──▶  ┌──────────────┐             ┌───────────────┐  │
  Light  ──ADC──▶  │   STM32F446   │◀── UART ──▶│     ESP32     │──┼── Wi-Fi ──▶ MQTT/TLS ──▶ Grafana
  Button ──EXTI─▶  │  (FreeRTOS)   │  framed     │  (ESP-IDF)    │  │                 │
  OLED   ◀─SPI──   │ sense/store/UI│  protocol   │ net/OTA/shadow│  │                 └──▶ Alerts
                   └──────────────┘             └───────────────┘  │
                    flash log ▲  watchdog ▲       OTA partitions    │
                    └───────────────────────────────────────────────┘
```

Two-MCU design: an STM32 sensor/UI node and an ESP32 connectivity gateway, linked by a framed, CRC-checked, versioned UART protocol (shared, host-unit-tested library).

## Headline Features

- FreeRTOS task architectures on both MCUs; watchdog-supervised
- Flash ring-log that survives power loss; low-power sleep between samples
- Device-shadow config: cloud settings flow down to the STM32 sample loop
- Store-and-forward telemetry buffering during outages
- End-to-end remote firmware updates for **both** MCUs (ESP32 OTA + relayed update over UART to the STM32)

## Definition of Done

- [ ] 72-hour unattended soak: no lockups, no data gaps beyond spec, dashboard live throughout
- [ ] Cloud config change reaches the STM32 sensor loop
- [ ] Remote firmware update delivered to both MCUs
- [ ] A stranger could rebuild the system from the docs alone; demo video recorded

## Status

🔲 Not started — see the [roadmap plan](https://github.com/BlindinShadow/embedded/blob/main/PLAN.md) for full details.
