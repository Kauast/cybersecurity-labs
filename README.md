# 🔐 Cybersecurity Labs

Laboratório prático de cibersegurança defensiva — varredura, análise, hardening e monitoramento.

[![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=flat)]()
[![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)]()

---

## 🎯 Objetivo

Estudar e praticar cibersegurança defensiva em ambiente controlado, cobrindo reconhecimento de rede, análise de vulnerabilidades, hardening de sistemas e monitoramento de segurança — sem impacto em ambientes reais.

> ⚠️ Todos os laboratórios são executados em redes isoladas e máquinas virtuais próprias.

---

## 🛠️ Tecnologias usadas

- Kali Linux / Parrot OS
- Nmap (varredura de rede)
- Wireshark (análise de tráfego)
- Metasploitable (alvo vulnerável para estudo)
- UFW / iptables (firewall)
- Fail2ban (proteção contra força bruta)
- ClamAV (antivírus Linux)
- Lynis (auditoria de segurança)
- VirtualBox (isolamento de ambiente)

---

## 🧱 Arquitetura

```
[ Host ]
   ├── [ VM: Kali Linux ]       ← máquina atacante (estudo)
   └── [ VM: Metasploitable ]   ← alvo vulnerável
         Rede: NAT isolada / Host-Only
```

> Diagrama completo: `/images/arquitetura.png`

---

## ⚙️ Passo a passo

### Lab 1 — Varredura de rede com Nmap

```bash
# Descoberta de hosts na rede
nmap -sn 192.168.1.0/24

# Varredura de portas e serviços
nmap -sV -sC -p- 192.168.1.100

# Detecção de OS
nmap -O 192.168.1.100
```

### Lab 2 — Análise de tráfego com Wireshark

```bash
# Captura em interface específica
wireshark -i eth0

# Filtros úteis no Wireshark:
# tcp.port == 80        → tráfego HTTP
# ip.addr == 10.0.0.1  → IPs específicos
# dns                   → apenas DNS
```

### Lab 3 — Hardening básico de servidor Linux

```bash
# Desabilitar login root via SSH
sudo sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config

# Configurar Fail2ban
sudo apt install fail2ban -y
sudo systemctl enable fail2ban

# Auditoria com Lynis
sudo lynis audit system
```

> Scripts completos disponíveis em `/scripts/`

---

## 🖼️ Prints

<!-- Adicionar capturas de tela dos laboratórios aqui -->
> Imagens disponíveis em `/images/`

---

## 📚 O que aprendi

- Varredura de redes e enumeração de serviços com Nmap
- Análise de pacotes e protocolos com Wireshark
- Hardening de servidores Linux (SSH, firewall, Fail2ban)
- Auditoria de segurança com Lynis
- Conceitos de segurança defensiva e monitoramento
- Configuração de ambientes isolados para estudo seguro
