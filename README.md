# 🖥️ Local Client-Server & LAN Networking Lab (macOS)

A hands-on networking lab demonstrating how a single physical machine can act as both a **client** and a **server** simultaneously, how **ports** and **loopback addresses** separate software processes, and how to expose a local web server to a **second device over a local Wi-Fi network (LAN)**.

---

## 🎯 Lab Objectives
* Understand the difference between physical hardware and logical **client/server software roles**.
* Observe how the **loopback interface (`127.0.0.1` / `localhost`)** routes local traffic internally.
* Use **port numbers** and macOS CLI tools (`lsof`, `ipconfig`) to inspect active network sockets and TCP connection states (`LISTEN`, `ESTABLISHED`, `TIME_WAIT`).
* Connect an external client (smartphone/tablet) to a local macOS web server over a private LAN IP (`192.168.x.x` / `10.0.x.x`).

---

## 🛠️ Prerequisites
* **OS:** macOS (tested on Apple Silicon / Intel Macs)
* **Tools:** Terminal, Python 3 (built-in or via Homebrew), a web browser, and a second device (phone/tablet) on the same Wi-Fi network.

---

## 🚀 Step-by-Step Lab Execution

### Phase 1: Single Machine, Dual Roles (`localhost`)
In this phase, one Mac runs both the web server software and the web browser client.

1. **Start the Web Server (Server Role):**
   Open Terminal and run Python's built-in HTTP module on port `8000`:
   ```bash
   python3 -m http.server 8000
   ```
   *By default, this binds to `0.0.0.0:8000`, listening on both the loopback interface and the active network adapter.*
<img width="1696" height="916" alt="image" src="https://github.com/user-attachments/assets/4cc73494-fb0c-4bd3-bb9e-8b9366b04102" />

2. **Access the Server Locally (Client Role):**
   Open a web browser on the same Mac and navigate to:
   ```text
   http://localhost:8000
   ```
   *(Alternatively, use `http://127.0.0.1:8000`)*
<img width="1198" height="689" alt="image" src="https://github.com/user-attachments/assets/78809c95-5cb2-4bff-af48-c8161746cd92" />

3. **Inspect Active Sockets & Ports:**
   Open a second Terminal tab (`Cmd + T`) and inspect the processes bound to port `8000`:
   ```bash
   lsof -i :8000
   ```
   **Expected Output:**
   * `Python` in a `LISTEN` state (`*:8000`).
   * Browser connections originating from an ephemeral high port (e.g., `52418`) connecting to `:8000` (`ESTABLISHED` during transfer, followed by `TIME_WAIT`).
<img width="1748" height="282" alt="image" src="https://github.com/user-attachments/assets/c21cf975-62e5-41d0-a587-addcbe028819" />

---

### Phase 2: Connecting a Second Device over Wi-Fi (LAN)
`localhost` only routes internally within the host machine. To allow a second device to reach the server, use the Mac's private LAN IP address.

1. **Retrieve the Mac's Local Wi-Fi IP Address:**
   In the second Terminal tab, query the `en0` (Wi-Fi) interface:
   ```bash
   ipconfig getifaddr en0
   ```
   *(Example output: `192.168.1.45`)*

2. **Verify macOS Firewall Permissions:**
   * When prompted by macOS, click **Allow** to let `Python` accept incoming network connections.
   * If configured manually: **System Settings > Network > Firewall > Options** → ensure **Python** is set to **Allow incoming connections**.

3. **Connect from the External Client:**
   * Ensure the second device (phone/tablet) is connected to the **same Wi-Fi SSID** (with VPN and cellular data disabled).
   * Open a mobile browser and navigate to:
     ```text
     http://<MAC_LOCAL_IP>:8000
     ```
     *(Example: `http://192.168.1.45:8000`)*

4. **Verify Server Access Logs:**
   Check the first Terminal window to confirm the incoming `GET / HTTP/1.1` request logged from the second device's LAN IP address.
<img width="1694" height="908" alt="image" src="https://github.com/user-attachments/assets/b457e689-fb8a-48f0-9d55-70fe14384530" />

---

## 🧠 Key Networking Takeaways
* **Client vs. Server:** Roles are defined by running software processes and socket states, not separate physical computers.
* **IP vs. Port:** An IP address identifies the **host device** on a network; a port number (`0–65535`) identifies the **specific application** on that host.
* **Ephemeral Connections:** Basic HTTP/1.0 transfers complete in milliseconds, transitioning sockets rapidly from `ESTABLISHED` to `TIME_WAIT` once payload delivery finishes.
* **LAN Segmentation:** Private IPv4 addresses (`192.168.x.x`, `10.x.x.x`) allow local peer-to-peer communication across the same subnet while remaining isolated from the public internet behind a NAT router.

---

## 🧹 Cleanup
Press `Ctrl + C` in the Terminal running the Python server to cleanly terminate the process and close port `8000`.
