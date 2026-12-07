---
lastmod: 2026-08-19T07:53:22+08:00
title: "Quick Start"
description: "Get up and running with Rackd quickly"
weight: 2
---


Get Rackd running in 5 minutes and perform essential operations.

## 1. Install and Start (1 minute)

```bash
# Download
curl -LO https://github.com/martinsuchenak/rackd/releases/latest/download/rackd-linux-amd64
chmod +x rackd-linux-amd64

# Bootstrap the first admin and start the server
export INITIAL_ADMIN_USERNAME=admin
export INITIAL_ADMIN_PASSWORD=your-secure-password
./rackd-linux-amd64 server
```

Open http://localhost:8080 and **sign in with the admin credentials you
set above** — authentication is required for everything (the CLI too).
For CLI convenience, create an API key in the web UI
(Settings → API Keys) and export it:

```bash
export RACKD_SERVER_URL=http://localhost:8080
export RACKD_TOKEN=your-api-key
```

## 2. Create First Datacenter (30 seconds)

```bash
# CLI
./rackd-linux-amd64 datacenter add --name "Main DC" --location "New York"

# Or via Web UI: Datacenters → Add Datacenter
```

## 3. Create First Network (30 seconds)

```bash
# Create network with CIDR
./rackd-linux-amd64 network add --name "Office LAN" --cidr "192.168.1.0/24"

# Or via Web UI: Networks → Add Network
```

## 4. Add First Device (1 minute)

```bash
# Add a server
./rackd-linux-amd64 device add \
  --name "web-server-01" \
  --description "Production web server"

# Or via Web UI: Devices → Add Device
```

## 5. Run Discovery Scan (2 minutes)

```bash
# Scan network for devices
./rackd-linux-amd64 discovery scan 192.168.1.0/24

# View discovered devices
./rackd-linux-amd64 discovery list
```

## 6. Basic Operations (1 minute)

```bash
# List all resources
./rackd-linux-amd64 datacenter list
./rackd-linux-amd64 network list
./rackd-linux-amd64 device list

# Get device details
./rackd-linux-amd64 device get <device-id>

# Update device
./rackd-linux-amd64 device update <device-id> --description "Updated description"
```

## Next Steps

- Explore the Web UI for visual management
- Set up device relationships and dependencies
- Configure automated discovery schedules
- Review the [CLI Reference](cli.md) for advanced commands
- Check [API Reference](api.md) for integration options

You now have a working Rackd installation with your first datacenter, network, and device!
