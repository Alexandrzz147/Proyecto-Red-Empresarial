# TABLA DE DIRECCIONAMIENTO IP – PROYECTO FINAL

**Matrícula:** 2026-0477  
**Sustitución de X.X:** 4.77

## Introducción

En esta sección se presenta el plan de direccionamiento IP de la infraestructura de red empresarial. Se detallan las subredes, máscaras, rangos de direcciones y distribución de las VLAN, tomando como referencia la matrícula 2026-0477 para la sustitución de los valores X.X. Este direccionamiento permitirá organizar la comunicación entre los diferentes segmentos de la red y establecer las direcciones correspondientes a routers, switches y dispositivos finales.
---

## 1. RESUMEN DE SUBREDES Y VLANs

### Switch Multicapa SMC1 / SWM1

| VLAN | Nombre | Hosts | Dirección de red | Máscara |
|---|---|---:|---|---|
| 2 | Servidores | 64 | 4.77.74.128/25 | 255.255.255.128 |
| 3 | Empleados | 100 | 4.77.74.0/25 | 255.255.255.128 |
| 4 | Finanzas | 25 | 4.77.75.0/27 | 255.255.255.224 |
| 5 | TI | 16 | 4.77.75.64/27 | 255.255.255.224 |
| 6 | WIFI | 350 | 4.77.72.0/23 | 255.255.254.0 |
| 7 | Nativa | N/A | No asignada | N/A |

### Router R3-DHCP

| VLAN | Nombre | Hosts | Dirección de red | Máscara |
|---|---|---:|---|---|
| 500 | Académicos | 20 | 4.77.75.32/27 | 255.255.255.224 |
| 300 | Docentes/Estudiantes | 1500 | 4.77.64.0/21 | 255.255.248.0 |
| P2P | R3-DHCP ↔ SMC1 | 2 | 4.77.75.96/30 | 255.255.255.252 |
| P2P | R3-DHCP ↔ R1 | 2 | 4.77.75.100/30 | 255.255.255.252 |
| P2P | R3-DHCP ↔ R2 | 2 | 4.77.75.104/30 | 255.255.255.252 |

---

## 2. ENLACES EXTERNOS

| Conexión | Dirección de red | Máscara |
|---|---|---|
| R3-DHCP ↔ ISP | 209.165.200.224/29 | 255.255.255.248 |
| Red pública Google | 8.8.8.0/24 | 255.255.255.0 |

### VLAN 999 (Administración/Nativa)

- VLAN 999 (Admin/Nativa): 4.77.75.112/28 (255.255.255.240) | Rango: 4.77.75.113 - 4.77.75.126 (Subred asignada para gestión).

---

## 3. DIRECCIONAMIENTO POR DISPOSITIVO

### ROUTER R3-DHCP (2911)

- Gig0/0/0 (Hacia R1): 4.77.75.101 | Máscara: 255.255.255.252
- Gig0/1/0 (Hacia R2): 4.77.75.105 | Máscara: 255.255.255.252
- Gig0/2/0 (Hacia SMC1): 4.77.75.97 | Máscara: 255.255.255.252
- Gig0/3/0 (Hacia ISP): 209.165.200.225 | Máscara: 255.255.255.248

### ROUTER ISP (2911)

- Gig0/0/0 (Hacia R3-DHCP): 209.165.200.226 | Máscara: 255.255.255.248
- Gig0/0 (Hacia Server Google): 8.8.8.1 | Máscara: 255.255.255.0

### ROUTER R1 (2911) - Router Standby HSRP

- Gig0/0/0 (Hacia R3-DHCP): 4.77.75.102 | Máscara: 255.255.255.252
- Gig0/0.300 (VLAN 300): 4.77.64.2 | Máscara: 255.255.248.0 | VIP HSRP: 4.77.64.1
- Gig0/0.500 (VLAN 500): 4.77.75.34 | Máscara: 255.255.255.224 | VIP HSRP: 4.77.75.33
- Gig0/0.999 (VLAN 999): 4.77.75.114 | Máscara: 255.255.255.240 | VIP HSRP: 4.77.75.113

### ROUTER R2 (2911) - Router Activo HSRP

- Gig0/1/0 (Hacia R3-DHCP): 4.77.75.106 | Máscara: 255.255.255.252
- Gig0/1.300 (VLAN 300): 4.77.64.3 | Máscara: 255.255.248.0 | VIP HSRP: 4.77.64.1
- Gig0/1.500 (VLAN 500): 4.77.75.35 | Máscara: 255.255.255.224 | VIP HSRP: 4.77.75.33
- Gig0/1.999 (VLAN 999): 4.77.75.115 | Máscara: 255.255.255.240 | VIP HSRP: 4.77.75.113

### SWITCH MULTICAPA SMC1 / SWM1 (3650)

- Gig1/1/1 (Puerto Enrutado R3): 4.77.75.98 | Máscara: 255.255.255.252
- Interface Vlan 2 (Servidores): 4.77.74.129 | Máscara: 255.255.255.128 (Gateway)
- Interface Vlan 3 (Empleados): 4.77.74.1 | Máscara: 255.255.255.128 (Gateway)
- Interface Vlan 4 (Finanzas): 4.77.75.1 | Máscara: 255.255.255.224 (Gateway)
- Interface Vlan 5 (TI): 4.77.75.65 | Máscara: 255.255.255.224 (Gateway)
- Interface Vlan 6 (WIFI): 4.77.72.1 | Máscara: 255.255.254.0 (Gateway)

### SWITCHES CAPA 2 (GESTIÓN)

- SW1 (2960 - VLAN 999): 4.77.75.116 | Máscara: 255.255.255.240 | GW: 4.77.75.113
- SW2 (2960 - VLAN 999): 4.77.75.117 | Máscara: 255.255.255.240 | GW: 4.77.75.113
- SW3 (2960 - VLAN 5 TI): 4.77.75.66 | Máscara: 255.255.255.224 | GW: 4.77.75.65
- SW4 (2960 - VLAN 6 WIFI): 4.77.72.2 | Máscara: 255.255.254.0 | GW: 4.77.72.1

### SERVIDORES ESTÁTICOS

- Server-PT Google: 8.8.8.8 | Máscara: 255.255.255.0 | GW: 8.8.8.1
- Server-PT MAIL (VLAN 2): 4.77.74.130 | Máscara: 255.255.255.128 | GW: 4.77.74.129
- Server-PT DNS-WEB-INT (VLAN 2): 4.77.74.131 | Máscara: 255.255.255.128 | GW: 4.77.74.129
- Server-PT FTP (VLAN 2): 4.77.74.132 | Máscara: 255.255.255.128 | GW: 4.77.74.129

### EQUIPO INALÁMBRICO CENTRAL

- WLC-3504 (VLAN 6 WIFI): 4.77.72.10 | Máscara: 255.255.254.0 | GW: 4.77.72.1

### DISPOSITIVOS FINALES (POR DHCP DESDE R3-DHCP)

- PC-PT Académico (VLAN 500): DHCP (Rango: 4.77.75.36 - 4.77.75.62) | GW: 4.77.75.33 | DNS: 4.77.74.131
- PC-PT Docente (VLAN 300): DHCP (Rango: 4.77.64.4 - 4.77.71.254) | GW: 4.77.64.1 | DNS: 4.77.74.131
- PCs Empleados 1, 2, 3 (VLAN 3): DHCP (Rango: 4.77.74.2 - 4.77.74.126) | GW: 4.77.74.1 | DNS: 4.77.74.131
- PC Finanzas (VLAN 4): DHCP (Rango: 4.77.75.2 - 4.77.75.30) | GW: 4.77.75.1 | DNS: 4.77.74.131
- PC Admin TI (VLAN 5): DHCP (Rango: 4.77.75.67 - 4.77.75.94) | GW: 4.77.75.65 | DNS: 4.77.74.131
- AP-BIBLIOTECA (VLAN 6): DHCP (Rango: 4.77.72.11 - 4.77.73.254) | GW: 4.77.72.1 | WLC: 4.77.72.10
- AP-LOBBY (VLAN 6): DHCP (Rango: 4.77.72.11 - 4.77.73.254) | GW: 4.77.72.1 | WLC: 4.77.72.10
- Laptops WiFi (VLAN 6): DHCP (Rango: 4.77.72.11 - 4.77.73.254) | GW: 4.77.72.1 | DNS: 4.77.74.131
  
---

**Proyecto académico:** Diseño e Implementación de Infraestructura de Red Empresarial.
