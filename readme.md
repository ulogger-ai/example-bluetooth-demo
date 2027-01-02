# uLogger Bluetooth Example

This example demonstrates how to integrate uLogger into a Bluetooth Low Energy (BLE) application running on a Silicon Labs EFR32 device. The embedded firmware logs binary debug data over BLE, and a companion Python script (`bluetooth.py`) receives the log, then publishes it to the uLogger cloud platform.

The uLogger agent is vendored into this project: the headers in `include/` and the static library in `lib/` are copied from the [embedded_agent](https://github.com/ulogger-ai/embedded_agent) distribution. The pinned version is in `include/ulogger_version.h` — currently **v1.2.6**.

## Prerequisites

- [Simplicity Studio 5](https://www.silabs.com/developers/simplicity-studio) with the Gecko SDK installed
- Python 3.9 or greater
- A supported Silicon Labs radio board (BRD4184A, BRD4184B, or EK4018A)
- A [uLogger](https://www.ulogger.ai) account
- GNU ARM Toolchain - GNU ARM v12.2.1
- Silicon Labs Gecko SDK Suite v4.4.3

---

## 1. Import the demo example into your worksapce

1. In Simplicity studio, click File->Import
2. Browse to folder where you checked out the uLogger example-bluetooth-demo
3. Select the Simplicity Studio (.sls) project and click next
4. Make Sure the SDK and toolchain text is not showing red. If it is red, that means you'll need to download those packages in the package manager. Click next.
5. Uncheck the box for `Use default location` and change the location to point the location where you downloaded the repo. It should include the name of the folder itself. An example would be `C:\my-demo-app\example-bluetooth-demo`
6. Click Finish to complete the import.
7. Expand the project and open the `example-bluetooth-demo.slcp` in the project files.
8. In the Project Details section, click the `...` in the top right corner and select `Force Generation` to complete the project setup.

![Force Generation](image/project-generation.png)

---

## 2. Create Your uLogger Account

1. Go to [ulogger.ai](https://www.ulogger.ai) and create an account.
2. Log in and follow the setup instructions to create a test application.
3. After creating the application, copy the **Application ID** displayed in the web application.

---

## 3. Configure the Firmware

All locations that require your credentials are marked with the comment pattern `ULOGGER TODO`. Search for this pattern in the project to find every location you need to update.

### Set the Application ID

Open `include/ulogger_config.h` and update the `APPLICATION_ID` define with the Application ID from your uLogger cloud account:

```c
// ULOGGER TODO
#define APPLICATION_ID <your_application_id>
```

### Select Your Board

Open `button_led.c` and update the board define to match your hardware:

```c
// ULOGGER TODO: Define which board you have BRD4184A, BRD4184B, or EK4018A
```

---

## 4. Configure the Python Script

### Download Your MQTT Certificates

1. Log in to the uLogger web application.
2. Click **Settings** in the navigation panel.
3. Click **Download MQTT Certificate**.
4. Extract the downloaded zip file and copy the following two files into the same directory as `bluetooth.py`:
   - `certificate.pem.crt`
   - `private.pem.key`

### Set Your Customer ID

Open `bt_example.json` and update the `customer_id` and `application_id` to match the values that you recorded in steps 3 and 4. If your account uses groups, also set `group_id` to the group your device belongs to (use `0` if you are not using groups) — `bluetooth.py` reads this value to build the MQTT topics.

---

## 5. Install Python Dependencies

```bash
pip install -r requirements.txt
```

---

## 6. Publish the AXF File to uLogger Cloud

The `.axf` file contains the debug symbols needed to decompress binary logs on the cloud. This file must be uploaded after each firmware build, and is called automatically as a project post-build step.

1. Download the uLogger upload client from [https://ulogger.ai/downloads.html](https://ulogger.ai/downloads.html).

### Post-build configuration file (`bt_example.json`)

The `bt_example.json` file in the project root stores the parameters used by the symbol-upload post-build step, and is also read by `bluetooth.py` to configure MQTT. The upload client reads this file so you do not have to pass every flag on the command line. Update the `customer_id`, `group_id`, and `application_id` fields in this file to match the values from your uLogger cloud account:

```json
{
    "customer_id": <your_customer_id>,
    "group_id": <your_group_id>,
    "application_id": <your_application_id>,
    ...
}
```

---

## 7. Build and Flash
Before loading the application, you'll need to flash the bootloader.

1. In the Simplicity Studio Project Explorer window, expand the `bootloader` folder and right click on `bootloader-apploader.hex` and then click `Flash to Device...`

![Force Generation](image/bootloader-flash.png)

2. Click the `Program` button to flash the bootloader

Build the Simplicity Studio project and flash it to your device. Once the device is running, execute the Python script which will connect over BLE, download the binary log, and upload it to the uLogger cloud:

```bash
python bluetooth.py
```

The script then stays connected and keeps running until you stop it with Ctrl-C. Once a minute it publishes a `heartbeat` metric for the device, which tells uLogger Cloud the device is alive, and an `rssi` metric with the signal strength in dBm that the device measures on the connection. When the device disconnects, for example when it resets after a hard fault, the script scans for it and connects again.

## 8. Generate Logs
Follow the log instructions that are displayed via the debug output in the console ITM channel. You can generate logs and a hard fault by pressing BUTTON0.

## How this example uses uLogger

This section is not part of the setup walkthrough — it describes what the demo code does, and what to change when you adapt it to your own hardware. For the full integration guide see the [embedded_agent README](https://github.com/ulogger-ai/embedded_agent).

### The log transfer cycle

`ble_transfer.c` follows a **seal → read → consume** cycle:

1. `ulogger_flush_pretrigger_to_nv()` pushes the pretrigger buffer into NV, then `ulogger_seal_nv_logs_for_transfer()` freezes the current NV contents and returns the size of that snapshot.
2. The snapshot is sent in chunks over the `log_data` GATT characteristic. Each notification is a 4-byte header — 16-bit offset, 16-bit total length — followed by up to 16 payload bytes, and the host ACKs each one.
3. When the host has ACKed everything, `ulogger_consume_nv_logs()` discards the snapshot.

The last step uses `ulogger_consume_nv_logs()` rather than `ulogger_clear_nv_logs()` deliberately. Clearing erases the whole region, which would destroy any log written *while the transfer was in flight*; consuming discards only the sealed snapshot, and flash is erased lazily as the region drains.

> **Duplicates after a reset.** The consume position lives in RAM, so a reset re-offers everything still physically present in the NV region — including entries already delivered but not yet erased. Expect duplicates of up to a region's worth of entries after a reset. This is the deliberate trade for not losing entries written during a transfer. Note that tick values cannot be used to de-duplicate, because the tick counter restarts at 0 on reset.

### Non-volatile storage layout

The regions are declared in `include/ulogger_config.h` and wired up in `app.c`:

| Region | Start | Size | Purpose |
|---|---|---|---|
| `ULOGGER_MEM_TYPE_DEBUG_LOG` | `0x62000` | 16 KB (2 flash pages) | Binary logs |
| `ULOGGER_MEM_TYPE_STACK_TRACE` | `0x66000` | 96 KB (12 flash pages) | Crash dumps |

Two things matter when you move these to suit your own flash map:

- **`end_addr` is inclusive.** Write it as `start + size - 1`. Getting this wrong makes the two regions overlap by a byte, which lets a log erase reach into the crash dump area.
- **`erase_granularity` must divide the region.** `app.c` sets it to the EFR32's `FLASH_PAGE_SIZE`, the same constant `ulogger_nv_mem_erase()` in `flash_driver.c` steps by. This lets the library reclaim space a page at a time instead of wiping the whole region. The library only uses the value if `start_addr` *and* the region length are both multiples of it — otherwise it silently falls back to whole-region erases. Call `ulogger_mem_get_erase_granularity()` to see what was actually accepted; it returns 0 when the value was rejected.

### Crash dumps

Crash dumps transfer over a separate `core_dump_data` characteristic using the same chunked protocol. When a dump is pending, the firmware holds the log snapshot and consumes it only after the dump has been sent, because the two regions are adjacent.

`fault_reboot_cb` runs once the dump is captured. As of agent v1.2.5 it takes the crash cause:

```c
static void fault_reboot(uint8_t cause) {
    (void)cause;   // one of ULOGGER_CRASH_CAUSE
    NVIC_SystemReset();
}
```

This demo resets the same way for every cause; an application that needs to recover differently from a watchdog bite than from a CPU fault can branch on `cause` here.

### `ulogger_config.h` is yours

`include/ulogger_config.h` holds your module list, application ID and NV addresses. It is **not** shipped by the agent distribution, so updating the vendored library will never overwrite your settings.

---

## Exploring the web platform
Now that you have successfully published logs into uLogger Cloud, lets review how to view those.

1. Click on the Hard Faults on the left navigation panel. You should see at least hard fault in the list.
2. Click on the error summary text to expand entry. You should see the full stack trace, hard fault status registers and general registers.

Let's move on to see more detailed logging.
1. Click on the Debug Logs on the left navigation. You should see at least one error message in the list. Click error text to expand the log message.
2. Click on the device address in the expanded entry. This opens the Device page for your device.
3. Click **Device Logs** on that page to open the log history for that specific device. You should now see several logs captured prior to the error message and hard-fault.

### Fix with AI
If you forked this repo and provide your github settings, you can send this context to your AI coding agent to analyze and create a pull request to fix for you. Even if you haven't configured your github settings, you can still follow the steps even though the pull request won't get generated.
1. Hold shift and click on the first log that you want to be included in the context and then the last log. This selects the range of interest if you don't want to send all logs as part of the context.
2. Click the Fix with AI button in the top right corner. This will display a new modal with your selected log context and the option to provide additional user context if desired.
3. Click submit to create the issue for the AI tools to analyze and fix.

There is more to explore in the web platform, but that is all that is covered in this demo. Check some of our other demos and videos to learn more!

## License

The uLogger libraries, headers, and example code in this repository are proprietary and provided under the [uLogger Embedded Software License](LICENSE). They may be used only to build firmware that sends data to the uLogger service. Files that carry another party's copyright notice remain under that party's terms.
