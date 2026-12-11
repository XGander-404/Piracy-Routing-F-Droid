# Preparation — Choose Your Connection Method

Before configuring F-Droid, choose how you want to route its network traffic.

You have three options:

## 1. Nym Mixnet — Recommended for Privacy

If you are willing to wait approximately 30 seconds to 3 minutes or longer, depending on network conditions and download size, I recommend trying **Nym Mixnet**.

Nym Mixnet is a privacy-oriented network that uses multi-hop routing and message mixing to make traffic analysis more difficult.

To use Nym Mixnet on Android without root access, you can use **Pollux**, a third-party SOCKS5 client for Termux.

Project:
https://github.com/Ch1ffr3punk/Pollux

Pollux provides a local SOCKS5 endpoint:

- Host: `127.0.0.1`
- Port: `1080`
- Protocol: SOCKS5

Install and launch Pollux by following the instructions in its repository. Keep it running while using F-Droid.

**Note:** Mixnet routing introduces additional latency. Actual performance depends on network conditions. Pollux is a third-party project, not an official Nym application.

## 2. Tor — A More Familiar Alternative

If you prefer a more familiar anonymity network, you can use **Tor**.

Tor routes connections through multiple relays and is generally more suitable for interactive browsing and downloads where lower latency matters.

You can use Tor through Tor Browser or create a local SOCKS5 endpoint using Termux.

Install Tor:

```bash
pkg update
pkg install tor -y