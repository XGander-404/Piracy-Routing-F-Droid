# Preparation — Choose a Route and Prepare the Device

This page explains the available routing choices before changing F-Droid settings. Choose **one** route first; combining several proxies without a clear design makes failures and leaks harder to diagnose.

## 1. Understand what must be routed

F-Droid may contact different hosts for:

- repository indexes and signed metadata;
- app descriptions, icons, and screenshots;
- APK downloads and repository mirrors;
- update checks and background refreshes.

The goal is to make the F-Droid client's own network requests use the selected route. This does **not** automatically route unrelated Android applications or all Termux processes.

## 2. Choose a routing method

### Option A — Tor

Tor is the most familiar option in this guide. It routes supported connections through the Tor network. It is suitable when the priority is a mature anonymity network and broad documentation, but it can be slower than a direct connection and some services restrict Tor exits.

**Termux note:** the Termux package repository provides a `tor` package. A basic local SOCKS listener can be configured, but a normal Tor daemon in Termux does not automatically include a working Snowflake transport setup. Do not paste random Snowflake bridge lines or assume that a Tor SOCKS port is using Snowflake.

Basic package installation:

```bash
pkg update
pkg install tor -y