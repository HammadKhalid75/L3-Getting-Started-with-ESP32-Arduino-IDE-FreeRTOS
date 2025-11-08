# ESP32-S3 FreeRTOS Demo: LED Blinking, Serial Output, and Compute Tasks

This repository contains a **FreeRTOS multitasking demo** for the **ESP32-S3-DevKitC-1 v1.1** board. It demonstrates three concurrent tasks with different priorities to showcase **preemptive scheduling**, **fixed-rate execution**, and **priority-based behavior** in a real-time system.

The code is located in the separate file: [`sketch.ino`](sketch.ino)

---

## Task Descriptions

| Task | Priority | Period | Purpose |
|------|----------|--------|--------|
| **TaskLED** | 3 (Highest) | 400 ms | Blinks onboard RGB LED in sequence: Red → Green → Blue → Off (150 ms ON, rest OFF). Uses `vTaskDelayUntil` for **fixed-rate scheduling**. |
| **TaskSerial** | 2 (Medium) | 1000 ms | Prints current time and free heap size every second via Serial. |
| **TaskCompute** | 1 (Lowest) | 200 ms | Runs a CPU-intensive arithmetic loop to simulate background load. |

---

## Serial Monitor Output

Expected output (every ~1 second):


![Serial Monitor Example](Screenshot_3.png)  

> **Note**: Actual heap values may vary slightly.
> 
---

## Experiments & Observations

### 1. **Priority Swap**  
**Change**: Set `TaskSerial` → priority **1**, `TaskCompute` → priority **2**  
**Observation**:  
Serial output becomes **irregular (high jitter)**.  
TaskCompute now preempts TaskSerial, delaying prints when both are ready.

---

### 2. **Heavier CPU Load**  
**Change**: Increase loop in `TaskCompute` from `50000` → `200000`  
**Observation**:  
**LED blinking remains perfectly stable** at 400 ms period.  
**Reason**: `TaskLED` has highest priority → preempts `TaskCompute` instantly.

---

### 3. **Period vs Execution Time**  
**Change**: Set `TaskLED` period = **200 ms**, ON time = **150 ms**  
**Duty cycle** = 150 / 200 = **75%**  
**What if ON time → period?**  
- At `ON = 190 ms` → 10 ms off → still stable  
- At `ON > period` (e.g., 250 ms) → `vTaskDelayUntil` **misses deadline** → schedule slips → **erratic blinking**

---

## Setup Instructions

1. **Hardware**: ESP32-S3-DevKitC-1 (v1.1)  
2. **IDE**: Arduino IDE (or PlatformIO)  
3. **Board**: Select **ESP32S3 Dev Module**  
4. **Libraries**:  
   ```bash
   Adafruit NeoPixel
   ```
5. **Upload & Monitor**:  
   - Baud rate: **115200**  
   - Open Serial Monitor to view output

---

## File Structure

```
├── sketch.ino                  ← Main FreeRTOS sketch
├── screenshots/
│   └── serial_output.png     ← Your serial monitor screenshot
└── README.md                 ← This file
```

---

## Learning Outcomes

- How **task priorities** affect timing
- Difference between `vTaskDelay` and `vTaskDelayUntil`
- Importance of **execution time < period** in real-time systems
- Preemptive multitasking on dual-core ESP32

---

Feel free to **fork**, **modify**, and **experiment**!  
Perfect for learning **real-time embedded systems** with FreeRTOS.

---

*Built with [Arduino-ESP32](https://github.com/espressif/arduino-esp32) + FreeRTOS*
