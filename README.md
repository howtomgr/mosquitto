# mosquitto Installation Guide

mosquitto is a free and open-source MQTT broker. Eclipse Mosquitto provides lightweight MQTT broker

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 1 core minimum
  - RAM: 128MB minimum
  - Storage: 100MB for data
  - Network: MQTT protocol
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 1883 (default mosquitto port)
  - MQTTS on 8883
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install mosquitto
sudo dnf install -y mosquitto

# Enable and start service
sudo systemctl enable --now mosquitto

# Configure firewall
sudo firewall-cmd --permanent --add-port=1883/tcp
sudo firewall-cmd --reload

# Verify installation
mosquitto --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install mosquitto
sudo apt install -y mosquitto

# Enable and start service
sudo systemctl enable --now mosquitto

# Configure firewall
sudo ufw allow 1883

# Verify installation
mosquitto --version
```

### Arch Linux

```bash
# Install mosquitto
sudo pacman -S mosquitto

# Enable and start service
sudo systemctl enable --now mosquitto

# Verify installation
mosquitto --version
```

### Alpine Linux

```bash
# Install mosquitto
apk add --no-cache mosquitto

# Enable and start service
rc-update add mosquitto default
rc-service mosquitto start

# Verify installation
mosquitto --version
```

### openSUSE/SLES

```bash
# Install mosquitto
sudo zypper install -y mosquitto

# Enable and start service
sudo systemctl enable --now mosquitto

# Configure firewall
sudo firewall-cmd --permanent --add-port=1883/tcp
sudo firewall-cmd --reload

# Verify installation
mosquitto --version
```

### macOS

```bash
# Using Homebrew
brew install mosquitto

# Start service
brew services start mosquitto

# Verify installation
mosquitto --version
```

### FreeBSD

```bash
# Using pkg
pkg install mosquitto

# Enable in rc.conf
echo 'mosquitto_enable="YES"' >> /etc/rc.conf

# Start service
service mosquitto start

# Verify installation
mosquitto --version
```

### Windows

```bash
# Using Chocolatey
choco install mosquitto

# Or using Scoop
scoop install mosquitto

# Verify installation
mosquitto --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/mosquitto

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
mosquitto --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable mosquitto

# Start service
sudo systemctl start mosquitto

# Stop service
sudo systemctl stop mosquitto

# Restart service
sudo systemctl restart mosquitto

# Check status
sudo systemctl status mosquitto

# View logs
sudo journalctl -u mosquitto -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add mosquitto default

# Start service
rc-service mosquitto start

# Stop service
rc-service mosquitto stop

# Restart service
rc-service mosquitto restart

# Check status
rc-service mosquitto status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'mosquitto_enable="YES"' >> /etc/rc.conf

# Start service
service mosquitto start

# Stop service
service mosquitto stop

# Restart service
service mosquitto restart

# Check status
service mosquitto status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start mosquitto
brew services stop mosquitto
brew services restart mosquitto

# Check status
brew services list | grep mosquitto
```

### Windows Service Manager

```powershell
# Start service
net start mosquitto

# Stop service
net stop mosquitto

# Using PowerShell
Start-Service mosquitto
Stop-Service mosquitto
Restart-Service mosquitto

# Check status
Get-Service mosquitto
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream mosquitto_backend {
    server 127.0.0.1:1883;
}

server {
    listen 80;
    server_name mosquitto.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name mosquitto.example.com;

    ssl_certificate /etc/ssl/certs/mosquitto.example.com.crt;
    ssl_certificate_key /etc/ssl/private/mosquitto.example.com.key;

    location / {
        proxy_pass http://mosquitto_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName mosquitto.example.com
    Redirect permanent / https://mosquitto.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName mosquitto.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/mosquitto.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/mosquitto.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:1883/
    ProxyPassReverse / http://127.0.0.1:1883/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend mosquitto_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/mosquitto.pem
    redirect scheme https if !{ ssl_fc }
    default_backend mosquitto_backend

backend mosquitto_backend
    balance roundrobin
    server mosquitto1 127.0.0.1:1883 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R mosquitto:mosquitto /etc/mosquitto
sudo chmod 750 /etc/mosquitto

# Configure firewall
sudo firewall-cmd --permanent --add-port=1883/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status mosquitto

# View logs
sudo journalctl -u mosquitto -f

# Monitor resource usage
top -p $(pgrep mosquitto)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/mosquitto"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/mosquitto-backup-$DATE.tar.gz" /etc/mosquitto /var/lib/mosquitto

echo "Backup completed: $BACKUP_DIR/mosquitto-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop mosquitto

# Restore from backup
tar -xzf /backup/mosquitto/mosquitto-backup-*.tar.gz -C /

# Start service
sudo systemctl start mosquitto
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u mosquitto -n 100
sudo tail -f /var/log/mosquitto/mosquitto.log

# Check configuration
mosquitto --version

# Check permissions
ls -la /etc/mosquitto
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 1883

# Test connectivity
telnet localhost 1883

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep mosquitto)

# Check disk I/O
iotop -p $(pgrep mosquitto)

# Check connections
ss -an | grep 1883
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  mosquitto:
    image: mosquitto:latest
    ports:
      - "1883:1883"
    volumes:
      - ./config:/etc/mosquitto
      - ./data:/var/lib/mosquitto
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update mosquitto

# Debian/Ubuntu
sudo apt update && sudo apt upgrade mosquitto

# Arch Linux
sudo pacman -Syu mosquitto

# Alpine Linux
apk update && apk upgrade mosquitto

# openSUSE
sudo zypper update mosquitto

# FreeBSD
pkg update && pkg upgrade mosquitto

# Always backup before updates
tar -czf /backup/mosquitto-pre-update-$(date +%Y%m%d).tar.gz /etc/mosquitto

# Restart after updates
sudo systemctl restart mosquitto
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/mosquitto

# Clean old logs
find /var/log/mosquitto -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/mosquitto
```

## Additional Resources

- Official Documentation: https://docs.mosquitto.org/
- GitHub Repository: https://github.com/mosquitto/mosquitto
- Community Forum: https://forum.mosquitto.org/
- Best Practices Guide: https://docs.mosquitto.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
