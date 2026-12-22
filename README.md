# BRECO: Brawijaya Smart Energy Conservation System

> **Status: unfinished competition prototype.** The ESP32 simulation stopped at the MQTT part, and the backend was never built. There is no schedule for continuing it. The repository is kept as a record of the design and of how far the code got.

BRECO is a concept for cutting electricity waste in university classrooms: detect whether a room is in use, and switch off the lights and air conditioning when it is not. We designed it for the IoT & Embedded System Challenge at TEKRA 2026, using the Faculty of Computer Science (FILKOM), Universitas Brawijaya as the pilot case.

## The problem

Classroom lights and AC are checked by hand, room by room, so they are sometimes left running in empty rooms. Our worksheet estimated the worst case for one faculty:

| Assumption | Value |
| --- | --- |
| Classrooms left on | 65 |
| Load per room (AC 3 kW + lights 0.4 kW) | 3.4 kW |
| Hours left on per day (18.00 to 06.00) | 12 |
| Active days per semester | 80 |
| Electricity tariff (P-2/TM) | Rp 1,523/kWh |
| **Estimated waste per semester** | **Rp 323,119,680** |

This is a calculation from assumptions, not a measurement.

## The design

This is what we proposed on paper. Most of it was not built; see the next section.

```mermaid
flowchart LR
    subgraph Room[Classroom]
        S[PIR, DHT22, BH1750, PZEM-004T] --> E[ESP32]
        E --> A[SSR for lights, IR transmitter for AC]
    end
    E -- JSON over MQTT --> N[Node-RED]
    N --> I[(InfluxDB)]
    N <--> B[Blynk dashboard]
```

1. The first person through the door triggers the PIR sensor. Lights and AC turn on, and the room is locked as active for 100 minutes, the length of a 2-credit class.
2. After 100 minutes, the system waits for the door to stay quiet for 5 minutes.
3. The lights are cut through the SSR. The AC gets an IR shutdown command instead of a power cut, to protect the compressor.
4. The PZEM-004T checks that the load really dropped. If it did not, an anomaly alert is sent.

The estimated hardware cost was Rp 450,000 per classroom.

## What is in the code

| Part | State |
| --- | --- |
| Room state logic (off, active, waiting) | Written. Timers are shortened to 30 s and 10 s for the simulation |
| PIR, DHT22, BH1750 | Read by the firmware. Temperature and light are only reported; they do not control anything |
| Light relay | Controlled by the firmware |
| AC control | Placeholder. Pin 27 is switched, but nothing is connected to it in the diagram, and there is no IR code |
| PZEM-004T | A custom chip is in the circuit, but the firmware never reads it. Voltage and current are fixed numbers, and power is derived from the on/off state |
| Anomaly alert | Written, but cannot trigger, because the simulated power is always 0 when the devices are off |
| MQTT | Connect and publish code is written. This is where the project stopped |
| Blynk | Code sends values to V1 to V9. It needs your own template and token |
| Node-RED and InfluxDB | Not built. The `[Node-RED]` and `[InfluxDB]` lines in the Serial Monitor are only printed text |

## Where MQTT got stuck

We planned to test MQTT inside the Wokwi simulation first. When we got there, we understood that the MQTT setup we needed required a paid Wokwi plan. We had no budget for it, so we stopped there.

For context, [Wokwi's documentation](https://docs.wokwi.com/guides/esp32-wifi) (checked in December 2026) says that reaching services on your own computer or network, such as a local MQTT broker, needs the Private Gateway, which is only for paying users. Our design used a local broker with Node-RED and InfluxDB. The free Public Gateway does allow outgoing internet connections, so the public HiveMQ broker used in `sketch.ino` may be reachable without paying. We have not verified that.

Anyone who picks this up should also check these points in the code. They come from reading it, and **none of them has been tested**:

- **Packet size.** The telemetry packet is about 264 to 276 bytes, while PubSubClient has a default buffer of 256 bytes. `publish()` then returns `false`, and the sketch does not check it. `mqttClient.setBufferSize(512)` would be the first thing to try.
- **Blocking connection.** `setup()` waits in `reconnectMQTT()` until the broker answers. If it never does, Blynk and the room logic never start.
- **Fixed client ID.** `BRECO-ESP32` is used on the public HiveMQ broker. Two running copies would keep disconnecting each other.

## Repository structure

```text
BRECO-IoT-Project/
├── README.md
└── simulation/
    ├── sketch.ino          ESP32 firmware (Arduino C++)
    ├── diagram.json        Wokwi circuit
    ├── libraries.txt       Arduino libraries
    └── chips/              Custom Wokwi chips for BH1750 and PZEM-004T
```

## Opening the simulation

1. Create an ESP32 project on [Wokwi](https://wokwi.com/).
2. Copy in the files from `simulation/`, and put the files from `chips/` next to `sketch.ino`.
3. Fill in your own Blynk template ID and token at the top of `sketch.ino`. Do not commit them.
4. Start the simulation and open the Serial Monitor.

Expect it to be incomplete, for the reasons above.

## Team

Duo Trio HaFaFa, Faculty of Computer Science, Universitas Brawijaya:

- Muhammad Haidar Abiyyah Yahya ([@darisees](https://github.com/darisees)), lead
- Muhammad Faiz ([@itsmuhammadfaiz](https://github.com/itsmuhammadfaiz))
- Fathir Rachman Wicaksono ([@Tyraurus](https://github.com/Tyraurus))

The BH1750 chip is by Gatul (MIT). The PZEM-004T chip is adapted from [this Wokwi example](https://wokwi.com/projects/396609649340376065).
