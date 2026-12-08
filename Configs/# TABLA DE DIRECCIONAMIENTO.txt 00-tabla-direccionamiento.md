# TABLA DE DIRECCIONAMIENTO IP – PROYECTO FINAL

**Matrícula:** 2026-0477  
**Sustitución de X.X:** 4.77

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

---

**Proyecto académico:** Diseño e Implementación de Infraestructura de Red Empresarial.
