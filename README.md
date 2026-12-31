LocalBeam

A lightweight, browser-based tool that converts your local server's IP address, port, and optional file path into a clickable URL and scannable QR code for quick mobile website testing over the same Wi-Fi network.

Features

- URL Generator — Generate local testing URLs using an IPv4 address and port.
- HTTP & HTTPS Support — Choose your preferred connection protocol.
- Custom File Paths — Open specific files or routes on your local server.
- QR Code Generation — Scan the generated QR code to open the website directly on your phone.
- Copy & Open URL — Quickly copy the generated link or open it directly.
- Connection Details Parsing — Paste terminal or network output to extract connection details.
- Responsive Interface — Clean, modern interface designed for convenient use.
- Light & Dark Themes — Switch between themes.
- Privacy Focused — Your entered IP address is processed locally in the browser.

How to Use

1. Start your development server on your computer.
2. Find your computer's local IPv4 address.
   - On Windows, run "ipconfig" in Command Prompt or PowerShell.
3. Ensure your phone and computer are connected to the same Wi-Fi network.
4. Open LocalBeam in your browser.
5. Enter your IPv4 address, port, protocol, and optional file path.
6. Copy the generated URL or scan the QR code using your phone.
7. Your website should open directly on your phone.

Example

If your development server is running at:

"192.168.1.24:5500"

LocalBeam generates:

"http://192.168.1.24:5500"

You can scan the QR code to open the generated URL on your mobile device.

Requirements

- A modern web browser
- JavaScript enabled
- A local development server
- Phone and computer connected to the same network
- Server configured to accept connections from other devices on the network

Privacy

LocalBeam runs directly in your browser. The IP address and connection details you enter are used to generate the testing URL locally and are not sent to a dedicated backend server.

Purpose

LocalBeam makes mobile website testing faster and easier by eliminating the need to manually type local development URLs on mobile devices.

---

LocalBeam — Your local server, on any phone.
