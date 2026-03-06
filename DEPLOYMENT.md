# Stealth Network: Production Deployment Guide

This guide outlines the steps to deploy the **Stealth Network** to a real-world production environment (e.g., Ubuntu 22.04 VPS).

## 1. 🏗️ Server Preparation

### Install Docker & Docker Compose
Connect to your server via SSH and run:
```bash
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl start docker
sudo systemctl enable docker
```

---

## 2. 📁 Project Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Sanjaykannan272005/steganography.git
   cd steganography
   ```

2. **Configure Environment Variables**:
   ```bash
   cp .env.example .env
   nano .env
   ```
   > [!IMPORTANT]
   > Fill in your real **RPC_URL**, **OPERATOR_PRIVATE_KEY**, and contract addresses in the `.env` file. These are essential for the system to interact with the blockchain.

---

## 3. 🚀 Launch the Network

Run the entire ecosystem using Docker Compose:
```bash
docker-compose up -d --build
```

### Verify Running Containers
```bash
docker-compose ps
```
You should see 5 services running: `dashboard`, `wallet-auth`, `receiver`, `sender`, and `p2p-node`.

---

## 4. 🌐 Accessing the Interfaces

By default, the following ports are exposed:
- **C2 Dashboard**: `http://YOUR_SERVER_IP:5000`
- **Identity & Auth**: `http://YOUR_SERVER_IP:5002`
- **Target Receiver**: `http://YOUR_SERVER_IP:5001`
- **Covert Sender**: `http://YOUR_SERVER_IP:5003`

---

## 5. 🛡️ Post-Deployment Security

1. **Firewall (UFW)**: Only allow essential traffic.
   ```bash
   sudo ufw allow 22/tcp
   sudo ufw allow 5000:5003/tcp
   sudo ufw allow icmp
   sudo ufw enable
   ```

2. **SSL (Recommended)**: For real production, use a reverse proxy like **Nginx** with **Certbot** to provide HTTPS on these ports.

---

## 🛠️ Troubleshooting

- **Check Logs**: `docker-compose logs -f [service_name]`
- **Restart All**: `docker-compose restart`
- **Permission Denied (Scapy)**: Docker containers are granted `NET_ADMIN` and `NET_RAW` capabilities in `docker-compose.yml`, which is required for network steganography.
