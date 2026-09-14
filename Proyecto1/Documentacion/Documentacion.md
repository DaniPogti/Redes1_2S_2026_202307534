# Manual Técnico: Proyecto de Redes (TechPark)
**Autor:** Daniel Alejandro Portillo Garcia
**Carnet:** 202307534

---

## 1. Topología Física y Arquitectura de la Red

La red está diseñada bajo un modelo jerárquico centrado en un Switch Multicapa (`SW_CORE` - Modelo 3650), el cual interconecta cuatro áreas funcionales distintas, garantizando segmentación, redundancia y alto rendimiento.

**Topología Completa:**

![alt text](image.png)

### 1.1 Capturas por Área
* **Área 1 (Centro de Datos):** 

![alt text](image-1.png)

* **Área 2 (Centro I+D):** 

![alt text](image-2.png)
* **Área 3 (Edificio Corporativo):** 

![alt text](image-3.png)

* **Área 4 (Planta Legacy):** 

![alt text](image-4.png)

---

## 2. Configuración Lógica (Capa 2)

### 2.1 Tabla de VLANs
Se segmentó la red por departamentos asignando IDs que terminan en el último dígito del carnet (4).

| ID VLAN | Nombre | Descripción |
| :---: | :--- | :--- |
| **14** | Gerencia | Red de empleados del edificio corporativo (Alas 1 y 2). |
| **24** | Investigacion | Red de alta disponibilidad para el Centro de I+D. |
| **34** | Produccion | Red Legacy para la planta de producción. |
| **44** | Servidores | Granja de servidores del Centro de Datos. |
| **54** | Visitantes | Red aislada inalámbrica (WLAN) para visitantes. |
| **94** | Nativa | VLAN de seguridad exclusiva para enlaces troncales (Trunks). |

### 2.2 VTP (VLAN Trunking Protocol)
* **Dominio:** Smart_3 | **Password:** proyecto12S2026

![alt text](image-5.png)

**Justificación del Switch Servidor:**
Se configuró el `SW_CORE` (Multicapa 3650) como servidor VTP primario debido a que es el equipo central de distribución lógica. Esto permite crear, administrar y propagar las VLANs desde un único punto hacia todos los switches de acceso (configurados como clientes VTP), minimizando errores de configuración manual en los extremos de la red.

### 2.3 Tabla de Asignación de Puertos (Acceso)
Puertos asignados exclusivamente para conexión a dispositivos finales:

| Switch | Puertos (Interfaces) | Asignación (Modo Acceso) |
| :--- | :--- | :--- |
| **SW_ACCESO_SRV** | Fa0/1 al Fa0/4 | VLAN 44 (Servidores) |
| **SW_ID_ALA_A** | Fa0/1 al Fa0/4 | VLAN 24 (Investigacion) |
| **SW_ID_ALA_B** | Fa0/1 al Fa0/4 | VLAN 24 (Investigacion) |
| **SW_CORP_ALA1** | Fa0/2 al Fa0/3 | VLAN 14 (Gerencia) |
| **SW_CORP_ALA1** | Fa0/10 | VLAN 54 (Visitantes - Hacia AP) |
| **SW_CORP_ALA2** | Fa0/2 al Fa0/3 | VLAN 14 (Gerencia) |
| **SW_PROD_ACC** | Fa0/1 | VLAN 34 (Produccion - Hacia Hub) |

---

## 3. Alta Disponibilidad y Redundancia

### 3.1 Spanning Tree Protocol (PVST) y Root Bridge

![alt text](image-6.png)
![alt text](image-7.png)
![alt text](image-8.png)

**Justificación del Root Bridge:**
Se configuró explícitamente el `SW_CORE` como Root Bridge (`spanning-tree vlan X root primary`). Al ser el equipo Multicapa con mayor capacidad de procesamiento y enrutamiento, forzarlo como "raíz" del árbol de expansión garantiza que el tráfico de todas las áreas tome la ruta más corta hacia los servidores y hacia otras VLANs, evitando cuellos de botella en switches de menor capacidad.

### 3.2 Etherchannel (LACP)

![alt text](image-9.png)

**Justificación de los Etherchannel:**
Se utilizaron dos grupos EtherChannel (Po1 hacia Servidores y Po2 hacia I+D) configurados con el protocolo estándar LACP (`mode active`). Se justifica su uso para:
1. Multiplicar el ancho de banda disponible hacia las zonas de mayor tráfico.
2. Proveer tolerancia a fallos: Si un cable físico del grupo se daña, el enlace lógico sigue funcionando sin provocar recálculos en Spanning Tree.

---

## 4. Análisis de Dominios de Colisión y Broadcast

### 4.1 Dominios de Broadcast
Un dominio de broadcast abarca a todos los dispositivos que recibirán una trama de difusión. Al utilizar enrutamiento Inter-VLAN en un switch Multicapa, cada VLAN se convierte en un dominio de broadcast aislado.

| Dominio | VLAN Asignada | Equipos Afectados |
| :---: | :--- | :--- |
| **1** | VLAN 14 | 4 PCs de Gerencia. |
| **2** | VLAN 24 | 8 PCs de I+D. |
| **3** | VLAN 34 | 3 PCs de Planta + Hub. |
| **4** | VLAN 44 | 4 Servidores. |
| **5** | VLAN 54 | Laptops de Visitantes. |
| **6** | VLAN 94 | Tráfico de control entre enlaces troncales. |

### 4.2 Dominios de Colisión
Cada puerto activo en un Switch operando en *Full-Duplex* genera su propio dominio de colisión aislado. 

| Dispositivo | Puertos Activos Generando Dominios | Total por Switch |
| :--- | :--- | :---: |
| **SW_CORE** | 6 puertos (Gig1/0/1 a Gig1/0/6) | 6 |
| **SW_ACCESO_SRV** | 4 Fa (Servidores) + 2 Gig (Hacia Core) | 6 |
| **SW_ID_DIST** | 2 Fa (Alas) + 2 Gig (Hacia Core) | 4 |
| **SW_ID_ALA_A** | 4 Fa (PCs) + 2 Fa (Troncales) | 6 |
| **SW_ID_ALA_B** | 4 Fa (PCs) + 2 Fa (Troncales) | 6 |
| **SW_CORP_DIST** | 2 Fa (Alas) + 1 Gig (Hacia Core) | 3 |
| **SW_CORP_ALA1** | 2 Fa (PCs) + 1 Fa (AP) + 2 Fa (Troncales) | 5 |
| **SW_CORP_ALA2** | 2 Fa (PCs) + 2 Fa (Troncales) | 4 |
| **SW_PROD_ACC** | 1 Fa (Hub) + 1 Gig (Core) | 2 |
| **Segmento Legacy** | El **HUB_LEGACY** (Half-Duplex) une sus 3 PCs y el enlace al switch en **1 solo dominio de colisión compartido masivo**. | - |
| **Segmento WLAN** | El **AP_VISITANTES** (CSMA/CA) y las laptops inalámbricas comparten **1 solo dominio de colisión**. | - |

---

## 5. Medios de Transmisión (Etiquetado y Justificación)

| Medio de Transmisión | Segmento de Uso | Justificación Técnica |
| :--- | :--- | :--- |
| **UTP Cobre Directo (Straight-Through)** | PCs a Switches, Servidores a Switches, Switches a Multicapa. | Estándar EIA/TIA para conectar dispositivos que operan en capas diferentes del modelo OSI (Capa 2 a Capa 3, Capa 2 a Capa 7). Utilizado en la mayor parte de la topología. |
| **UTP Cobre Cruzado (Crossover)** | `SW_PROD_ACC` a `HUB_LEGACY`. Switches a Switches (`SW_ID_ALA_A` a `B`). | Requerido para conectar equipos que transmiten y reciben por los mismos pines (ej. Switch a Switch, o Switch a Hub) si no se utiliza Auto-MDIX. |
| **Cable Inalámbrico (Ondas RF)** | `AP_VISITANTES` a Laptops. | Permite la movilidad del área de visitantes utilizando el estándar 802.11 (Módulo WPC300N). |
| **Fibra Óptica** | Enlaces Backbone (Core a Switches de Distribución). | (Simulado lógicamente). Se justifica en redes físicas reales para los enlaces troncales principales para evitar atenuación electromagnética y soportar gran ancho de banda. |

---

## 6. Presupuesto Estimado (Hardware Físico)

Estimación de costos para la implementación física de la red simulada:

| Equipo / Material | Cantidad | Costo Unitario Estimado (USD) | Subtotal (USD) |
| :--- | :---: | :---: | :---: |
| Switch Multicapa Cisco Catalyst 3650 24-Port (SW_CORE) | 1 | 2,500 | 2,500 |
| Switch Cisco Catalyst 2960-X 24-Port | 7 | 800 | 5,600 |
| Access Point Cisco Aironet (Visitantes) | 1 | 350 | 350 |
| Hub de red genérico (Simulación Legacy) | 1 | 50 | 50 |
| Módulos SFP de Fibra (1Gbps) para enlaces troncales | 4 | 150 | 600 |
| Bobina de Cable UTP Cat6 (1000 ft / 305m) | 3 | 180 | 540 |
| Materiales pasivos (Patch Cords, Jacks, Patch Panels) | Lote | 500 | 500 |
| **Total Estimado del Proyecto** | | | **10,140** |

---

## 7. Lista de Comandos Utilizados (Por Dispositivo)

A continuación, las configuraciones exactas ingresadas en la CLI de cada dispositivo de la red.

### 7.1 SW_CORE
```
text
enable
configure terminal
hostname SW_CORE
ip routing
vtp mode server
vtp domain Smart_3
vtp password proyecto12S2026
vlan 14
name Gerencia
vlan 24
name Investigacion
vlan 34
name Produccion
vlan 44
name Servidores
vlan 54
name Visitantes
vlan 94
name Nativa
exit
# Trunk principal
interface range GigabitEthernet 1/0/5 - 6
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 94
exit
# EtherChannel 1 y 2
interface port-channel 1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 1/0/1 - 2
channel-group 1 mode active
no shutdown
exit
interface port-channel 2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 1/0/3 - 4
channel-group 2 mode active
no shutdown
exit
# Spanning Tree Root
spanning-tree mode pvst
spanning-tree vlan 14,24,34,44,54,94 root primary
# SVIs (Gateways)
interface vlan 14
ip address 192.168.14.1 255.255.255.0
no shutdown
interface vlan 24
ip address 192.168.24.1 255.255.255.0
no shutdown
interface vlan 34
ip address 192.168.34.1 255.255.255.0
no shutdown
interface vlan 44
ip address 192.168.44.1 255.255.255.0
no shutdown
interface vlan 54
ip address 192.168.54.1 255.255.255.0
no shutdown
exit
```

### 7.2 SW_ACCESO_SRV
```
enable
configure terminal
hostname SW_ACCESO_SRV
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
# EtherChannel al Core
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 0/1 - 2
channel-group 1 mode active
no shutdown
exit
# Puertos de acceso
interface range FastEthernet 0/1 - 4
switchport mode access
switchport access vlan 44
exit
```

### 7.3 SW_ID_DIST
```
enable
configure terminal
hostname SW_ID_DIST
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
banner motd #Acceso Restringido - TechPark_202307534#
# EtherChannel al Core
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 0/1 - 2
channel-group 2 mode active
no shutdown
exit
# Trunks a las Alas A y B
interface range FastEthernet 0/23 - 24
switchport mode trunk
switchport trunk native vlan 94
exit
```

### 7.4 SW_ID_ALA_A y SW_ID_ALA_B
```
enable
configure terminal
hostname SW_ID_ALA_A
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
# Trunks
interface range FastEthernet 0/22 - 23
switchport mode trunk
switchport trunk native vlan 94
exit
# Acceso
interface range FastEthernet 0/1 - 4
switchport mode access
switchport access vlan 24
exit
```
### 7.5 SW_CORP_DIST
```
enable
configure terminal
hostname SW_CORP_DIST
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
banner motd #Acceso Restringido - TechPark_202307534#
# Trunk al Core
interface GigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
exit
# Trunks a las Alas 1 y 2
interface range FastEthernet 0/1 - 2
switchport mode trunk
switchport trunk native vlan 94
exit
```

### 7.6 SW_CORP_ALA1
```
enable
configure terminal
hostname SW_CORP_ALA1
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
# Trunks
interface FastEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
interface FastEthernet 0/24
switchport mode trunk
switchport trunk native vlan 94
exit
# Acceso
interface range FastEthernet 0/2 - 3
switchport mode access
switchport access vlan 14
interface FastEthernet 0/10
switchport mode access
switchport access vlan 54
exit
```

### 7.7 SW_CORP_ALA2
```
enable
configure terminal
hostname SW_CORP_ALA2
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
# Trunks
interface FastEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
interface FastEthernet 0/24
switchport mode trunk
switchport trunk native vlan 94
exit
# Acceso
interface range FastEthernet 0/2 - 3
switchport mode access
switchport access vlan 14
exit
```

### 7.8 SW_PROD_ACC
```
enable
configure terminal
hostname SW_PROD_ACC
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
# Trunk al Core
interface GigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
exit
# Acceso al Hub
interface FastEthernet 0/1
switchport mode access
switchport access vlan 34
exit
```

## 8 Evidencia de Pruebas

### 8.1 Show Spanning Tree
![alt text](image-10.png)

### 8.2 Show Etherchannel Summary
![alt text](image-11.png)
### 8.3 Show Interfaces Trunk
![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)

### 8.4 Pruebas de Conectividad (Ping)
![alt text](image-15.png)
![alt text](image-16.png)
![alt text](image-17.png)
![alt text](image-18.png)