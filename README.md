# F-Droid Privacy Routing Guide

This repository contains a practical guide to improving the network privacy of F-Droid on Android using proxy routing, Tor, Nym Mixnet, and IPFS.

The documentation is split into three parts:

- **Preparation** — choose a routing method, prepare the required tools, and understand DNS and IPFS limitations.
- **Set Routing and Test** — configure the supported proxy and IPFS gateway options in F-Droid, then test the connection.
- **FAQ** — answers to common questions and troubleshooting guidance.

Both English and Russian versions are provided.

## Important: Read Before Configuring

This guide does not promise complete anonymity or guarantee that every F-Droid request will use a proxy.

Android applications do not automatically inherit a SOCKS5 proxy started in Termux. F-Droid must explicitly support the proxy type you configure, or a compatible local adapter must be used.

IPFS is a content-addressed distribution protocol, not an anonymity network. Running an IPFS node does not automatically route F-Droid traffic through IPFS or hide the node's network address.

Always keep repository signature verification and APK signature verification enabled.

## Documentation

### English

- [Preparation](./Preparation.EN.md)
- [Set Routing and Test](./Set-Routing-and-Test.EN.md)
- [FAQ](./FAQ.EN.md)

### Русский

- [Подготовка](./Preparation.RU.md)
- [Настройка маршрута и проверка](./Set-Routing-and-Test.RU.md)
- [Часто задаваемые вопросы](./FAQ.RU.md)

## Supported Components

- [F-Droid](https://f-droid.org/)
- [Tor Project](https://www.torproject.org/)
- [Nym Mixnet](https://nym.com/)
- [Pollux](https://github.com/Ch1ffr3punk/Pollux)
- [IPFS Kubo](https://github.com/ipfs/kubo)
- [Termux](https://termux.dev/)

## Security Principles

1. Do not expose local administrative APIs to the public network.
2. Do not assume that a proxy setting applies to every Android application.
3. Do not disable cryptographic signature verification.
4. Do not use untrusted mirrors or gateways merely to improve download speed.
5. Test each network route independently before combining components.
6. Treat DNS caching, encrypted DNS, proxy routing, and IPFS as separate mechanisms.

## Disclaimer

This repository is an independent community guide. It is not affiliated with or endorsed by F-Droid, Tor Project, Nym, or the IPFS project.

Network behaviour depends on Android version, application version, proxy implementation, network conditions, and device configuration. Verify the behaviour of your own setup.