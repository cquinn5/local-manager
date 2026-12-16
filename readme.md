# Local Manager

Local Manager is a lightweight, local-first application management platform for
home labs and small offices. Hosted by one controller on the operator's network,
it provides a browser-based place to manage supported devices and applications.

## Goals

- Discover and enroll devices on the local network.
- View device health and resource information, with clear status freshness.
- Deploy and recover applications using repeatable scripts.
- Inspect and manage containers without relying on separate command-line tools.
- Keep access private: no direct public-internet exposure; remote access is
  through a user-configured secure tunnel.

Managed devices do not need Local Manager installed. Available operations depend
on the interfaces each device supports; installing Local Manager on a device is
optional and may add capabilities.

See the [product requirements](./docs/prd-001.md) for the broader product goals
and feature scope.
