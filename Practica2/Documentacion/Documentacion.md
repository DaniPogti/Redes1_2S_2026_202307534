# Manual Técnico e Informe de Desarrollo
**Práctica 2: Red de la Ciudad Comercial Cayalá**

---

## Fase 1: Propuesta de Zonas y Análisis Operativo
Se seleccionaron 5 zonas reales del complejo Cayalá, asignando la cantidad de hosts obligatorios y estableciendo las VLANs correspondientes (con terminación 4, basada en el carnet) para estructurar la red.

### Zona 1: Área Comercial
*   **VLAN y Hosts:** VLAN 14, 60 hosts.
*   **Rol Operativo:** Constituye el núcleo comercial abierto al público, concentrando tiendas minoristas y plazas principales. Utilizado por clientes y sistemas de punto de venta.
*   **Volumen de Tráfico:** Alto. Demanda constante por transacciones comerciales y servicios al cliente.
*   **Nivel de Criticidad:** Alto. Una caída en la red paraliza las ventas y la facturación, afectando directamente los ingresos del complejo.

### Zona 2: Área de Restaurantes
*   **VLAN y Hosts:** VLAN 24, 28 hosts.
*   **Rol Operativo:** Sector dedicado a restaurantes, cafés y sistemas de pedidos o reservas. Utilizado por comensales y personal de servicio.
*   **Volumen de Tráfico:** Medio/Alto. Ráfagas de datos durante horarios de comida y procesamiento de pagos.
*   **Nivel de Criticidad:** Media. Su interrupción afecta el servicio local, pero no compromete la operatividad general del complejo urbano.

### Zona 3: Área Residencial
*   **VLAN y Hosts:** VLAN 34, 12 hosts.
*   **Rol Operativo:** Complejo de apartamentos y áreas de vivienda. Utilizado por residentes para administración de accesos y domótica centralizada de los edificios.
*   **Volumen de Tráfico:** Bajo a Medio. Tráfico aislado y predecible.
*   **Nivel de Criticidad:** Baja. La pérdida de conectividad hacia el resto del complejo comercial no afecta la seguridad habitacional básica.

### Zona 4: Área de Oficinas y Corporativa
*   **VLAN y Hosts:** VLAN 44, 50 hosts.
*   **Rol Operativo:** Edificios de oficinas, clínicas y espacios de coworking. Utilizado por empleados corporativos y empresas arrendatarias.
*   **Volumen de Tráfico:** Alto. Requiere transferencia de archivos pesados, bases de datos y comunicaciones empresariales.
*   **Nivel de Criticidad:** Alta. Exige alta disponibilidad; un corte interrumpe las operaciones de múltiples empresas externas.

### Zona 5: Centro de Control y Seguridad
*   **VLAN y Hosts:** VLAN 54, 7 hosts.
*   **Rol Operativo:** Monitoreo de CCTV, control de talanqueras, alarmas y administración central de la red. Utilizado exclusivamente por personal de seguridad y TI.
*   **Volumen de Tráfico:** Bajo en cantidad de dispositivos físicos, pero con transmisión constante de video y telemetría.
*   **Nivel de Criticidad:** Muy Alta. Es el cerebro operativo; no puede perder conexión bajo ninguna circunstancia, justificando enlaces completamente redundantes.

---

## Fase 2: Enlaces Físicos y Topología de Red
Se implementó una topología híbrida que combina Malla Parcial (Partial Mesh) para las zonas críticas y Estrella (Star) para las zonas secundarias.

### 2.1 Distribución de Equipos y Justificación de Diseño
Se utilizaron switches Cisco 3560 para el núcleo/distribución y Cisco 2960 para el acceso.
*   **Malla Parcial (Zonas Críticas):**
    *   **Zona 5 (Seguridad - SW5_Core):** Switch multicapa Cisco 3560. Es el cerebro de la red, interconectado directamente con la Zona 1 y la Zona 4 con enlaces dobles redundantes para asegurar alta disponibilidad.
    *   **Zona 1 (Comercial - SW1_Main):** Switch Cisco 2960. Conectado hacia la Zona 5 mediante 2 enlaces físicos paralelos (EtherChannel) debido a su alto volumen de tráfico. Mantiene un enlace de respaldo hacia la Zona 4.
    *   **Zona 4 (Corporativa - SW4_Main):** Switch Cisco 2960. Conectado hacia la Zona 5 con 2 enlaces físicos paralelos (EtherChannel) por el tráfico pesado, y cierra el anillo conectándose a la Zona 1.
*   **Topología Estrella (Zonas Secundarias):**
    *   **Zona 2 (Gastronómica - SW2_Main):** Conectado mediante un enlace físico simple a la Zona 1, ya que su criticidad es media.
    *   **Zona 3 (Residencial - SW3_Main):** Conectado mediante un enlace físico simple a la Zona 4, dado su tráfico predecible y baja criticidad.

### 2.2 Dominios de Colisión
En esta red (sin hubs), cada puerto del switch delimita un único dominio de colisión. Por ejemplo, en la Zona 1 con 60 hosts, existirán 60 dominios de colisión distintos a nivel de acceso. Esta segmentación micro-física es ideal para eliminar colisiones de red y otorgar ancho de banda dedicado a cada dispositivo de Cayalá.

### 2.3 Puertos y Cableado
*   **Núcleo (Copper Cross-Over):**
    *   `SW5_Core` hacia `SW1_Main`: Fa0/1 y Fa0/2 (EtherChannel).
    *   `SW5_Core` hacia `SW4_Main`: Fa0/3 y Fa0/4 (EtherChannel).
    *   `SW1_Main` hacia `SW4_Main`: Fa0/24.
*   **Zonas Secundarias (Copper Cross-Over):**
    *   `SW1_Main` (Gi0/1) hacia `SW2_Main` (Gi0/1).
    *   `SW4_Main` (Gi0/1) hacia `SW3_Main` (Gi0/1).
*   **Hosts (Copper Straight-Through):**
    *   Se utilizaron los puertos Fa0/10 y Fa0/11 en todos los switches para conectar 2 PCs de prueba por zona.

---

## Fase 3: Segmentación de Capa 2 (VLANs y VTP)

### 3.1 Configuración de VTP (Dominio y Modo)
Todos los switches operan en modo servidor para sincronizar la base de datos de VLANs.
```text
enable
configure terminal
vtp mode server
vtp domain 202307534
vtp password usac
```

### 3.2 Creación de VLANs (en SW5_Core)

```
vlan 14
 name COMERCIAL
vlan 24
 name GASTRONOMICA
vlan 34
 name RESIDENCIAL
vlan 44
 name CORPORATIVA
vlan 54
 name SEGURIDAD
vlan 99
 name NATIVA
vlan 999
 name BLACKHOLE
exit
```

### 3.3 Enlaces Troncales y Puertos de Acceso
Se encapsuló con dot1q (en el 3560), se asignó la VLAN 99 como nativa y se restringió el tráfico a las VLANs necesarias.

*   **SW5_CORE:**
```
interface range FastEthernet 0/1-4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 54
exit
```

* **SW1_MAIN:**
```
interface range FastEthernet 0/1-2 , FastEthernet 0/24 , GigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 14
exit
```
(Configuración análoga aplicada en SW2_MAIN, SW3_MAIN y SW4_MAIN para sus respectivas VLANs).

### Seguridad: Aislamiento en VLAN Blackhole (999)

Todos los puertos sin uso fueron apagados y enviados a la VLAN 999.
Ejemplo en SW5_CORE:
```
interface range FastEthernet 0/5-9 , FastEthernet 0/12-24 , GigabitEthernet 0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```

## Fase 4: Resiliencia y Agregación de Enlaces

### 4.1 Spanning Tree Protocol (Rapid PVST+)

    Se habilitó Rapid PVST+ globalmente y se forzó a cada switch principal a ser el Root Bridge de su respectiva VLAN reduciendo la prioridad a 4096.
```
spanning-tree mode rapid-pvst
spanning-tree vlan X priority 4096
```

### 4.2 Informe de Desarrollo: Configuración de EtherChannel (LACP)

    Se requirió agrupar los enlaces del núcleo. Durante la implementación inicial, Packet Tracer arrojó el error %EC-5-CANNOT_BUNDLE2 (vlan mask is different) y los puertos quedaron en estado suspendido (SD).

    Solución adoptada: Se procedió a limpiar las interfaces físicas y virtuales, agrupando los puertos en limpio y aplicando la configuración troncal directamente en la interfaz port-channel para que los puertos físicos la heredaran sin conflictos.

* **Comandos de solución (Ejemplo en SW5_CORE):**

```
configure terminal
no interface port-channel 1
no interface port-channel 2

interface range FastEthernet 0/1-4
 no switchport trunk allowed vlan
 no switchport trunk native vlan
 no switchport mode trunk
 no switchport trunk encapsulation dot1q
 no channel-group 1 mode active
 no channel-group 2 mode active
exit

interface range FastEthernet 0/1-2
 channel-group 1 mode active
 no shutdown
exit

interface range FastEthernet 0/3-4
 channel-group 2 mode active
 no shutdown
exit

interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
 no shutdown
exit
```
Tras aplicar esta solución en el Core, SW1 y SW4, LACP negoció correctamente y el estado cambió a (SU) (Layer 2 In-Use).

## Fase 5: Direccionamiento IP y Enrutamiento Inter-VLAN

### 5.1 Esquema de Subredes y Asignación
    Se utilizó el tercer octeto para identificar la VLAN (/24). El gateway es la primera IP (.1).

* **VLAN 14: 192.168.14.0 (PCs .10 y .11)**

* **VLAN 24: 192.168.24.0 (PCs .10 y .11)**

* **VLAN 34: 192.168.34.0 (PCs .10 y .11)**

* **VLAN 44: 192.168.44.0 (PCs .10 y .11)**

* **VLAN 54: 192.168.54.0 (PCs .10 y .11)**

### 5.2 Configuración SVI en SW5_CORE

    Para permitir la conectividad entre zonas y generar la tabla de ruteo, se configuraron interfaces virtuales en el switch multicapa central:
```
configure terminal
ip routing

interface vlan 14
 ip address 192.168.14.1 255.255.255.0
 no shutdown
exit
```
(Repetido para las VLANs 24, 34, 44 y 54).

### 5.3 Verificación y Pruebas

Captura de Tabla de Ruteo (show ip route):
Se comprueba que las 5 redes están directamente conectadas (C).

Prueba de Ping entre zonas:
Ping desde PC1 (Zona 1 - 192.168.14.10) hacia PC3 (Zona 2 - 192.168.24.10).

El ping fue exitoso, verificando la conectividad total inter-VLAN gracias a las SVI.

![alt text](image-30.png)
![alt text](image-31.png)