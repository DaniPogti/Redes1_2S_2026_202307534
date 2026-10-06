# Fase 1: Propuesta de Zonas y Analisis Operativo
 Seleccionado 5 zonas del complejo Cayala asignado a la cantidad de host obligatorios y estableciendo las VLANS (terminacion 4) para estructurar la red.

 ## Zona 1: Area Comercial

    VLAN y Hosts: VLAN 14, 60 hosts.

    Rol Operativo: Constituye el núcleo comercial abierto al público, concentrando tiendas minoristas y plazas principales. Utilizado por clientes y sistemas de punto de venta.  

    Volumen de Tráfico: Alto. Demanda constante por transacciones comerciales y servicios al cliente.

    Nivel de Criticidad: Alto. Una caída en la red paraliza las ventas y la facturación, afectando directamente los ingresos del complejo.

 ## Zona 2: Area Restaurantes

    VLAN y Hosts: VLAN 24, 28 hosts

    Rol Operativo: Sector dedicado a restaurantes, cafés y sistemas de pedidos o reservas. Utilizado por comensales y personal de servicio.

    Volumen de Tráfico: Ráfagas de datos durante horarios de comida y procesamiento de pagos.

    Nivel de Criticidad: Media. Su interrupción afecta el servicio local, pero no compromete la operatividad general del complejo urbano.

 ## Zona 3: Area Recidencial

    VLAN y Hosts: VLAN 34, 12 hosts

    Rol Operativo: Complejo de apartamentos y áreas de vivienda. Utilizado por residentes para administración de accesos y domótica centralizada de los edificios.

    Volumen de Tráfico: Bajo a Medio. Tráfico aislado y predecible

    Nivel de Criticidad: Baja. La pérdida de conectividad hacia el resto del complejo comercial no afecta la seguridad habitacional básica

 ## Zona 4: Area de Oficinas y Corporativa
 
    VLAN y Hosts: VLAN 44, 50 hosts

    Rol Operativo: Edificios de oficinas, clínicas y espacios de coworking. Utilizado por empleados corporativos y empresas arrendatarias.

    Volumen de Tráfico: Alto. Requiere transferencia de archivos pesados, bases de datos y comunicaciones empresariales.

    Nivel de Criticidad: Alta. Exige alta disponibilidad; un corte interrumpe las operaciones de múltiples empresas externas.

 ## Zona 5: Centro de Control y Seguridad
 
    VLAN y Hosts: VLAN 54, 7 hosts.

    Rol Operativo: Monitoreo de CCTV, control de talanqueras, alarmas y administración central de la red. Utilizado exclusivamente por personal de seguridad y TI.

    Volumen de Tráfico: Bajo en cantidad de dispositivos físicos, pero con transmisión constante de video y telemetría

    Nivel de Criticidad: Muy Alta. Es el cerebro operativo; no puede perder conexión bajo ninguna circunstancia, justificando enlaces completamente redundantes.

## Justificacion del diseño de topologia Fase 2

    La zona 1 y la Zona 4 requieren agregacion de enlaces por su volumen de trafico. POr otro lado la zona 5 obligatoriamente necesita al menos 2 enlaces fisicos redundantes por su alta criticalidad.

# Fase 2: Enlaces Fisicos y Switches

Implementando topologia hibrida de Malla Parcial para zonas criticas y de Estrella para zonas secundarias.

## Distribucion de equipos y enlaces fisicos

Switches 350 para el nucleo/distribucion y 2960 para el acceso de host

### Nucleo de alta criticidad Malla parcial

    - Zona 5 (Seguridad - SW5_Core): Al ser el cerebro de la red, utilizaremos un switch multicapa Cisco 3560. Estará interconectado con la Zona 1 y la Zona 4.   

    - Zona 1 (Comercial - SW1_Main): Switch Cisco 2960. Se conectará hacia la Zona 5 mediante 2 enlaces físicos paralelos (preparados para EtherChannel) debido a su alto volumen de tráfico. Además, tendrá un enlace físico directo hacia la Zona 4 para cerrar el anillo de redundancia. (Nota: Para conectar 60 hosts, este switch principal deberá conectarse en cascada a otros dos o tres switches 2960 dentro de su misma zona).   

    - Zona 4 (Corporativa - SW4_Main): Switch Cisco 2960. Se conectará hacia la Zona 5 con 2 enlaces físicos paralelos (EtherChannel) por el tráfico pesado, y mantendrá el enlace de respaldo hacia la Zona 1. 

### Zonas Secundarias Estrella

    -Zona 2 (Gastronómica - SW2_Main): Switch Cisco 2960. Se conectará mediante un único enlace físico al switch de la Zona 1, ya que su criticidad es media y un enlace simple es suficiente. (Requerirá interconectar al menos dos 2960 para alcanzar los 28 hosts).   

    -Zona 3 (Residencial - SW3_Main): Switch Cisco 2960. Se conectará mediante un único enlace físico al switch de la Zona 4, dado su tráfico aislado y predecible.

## Justificacion de Diseño 

    -Topología Híbrida: combinar al menos 2 tipos de topologías. La malla parcial central garantiza que si un enlace o switch principal falla entre las zonas 1, 4 o 5, el tráfico encontrará una ruta alternativa por el protocolo STP que se configurara después. La topología de estrella para las zonas 2 y 3 ahorra puertos y cables donde la redundancia extrema no está justificada económicamente.   
    
    -Alta Disponibilidad: Las zonas críticas (1, 4 y 5) cuentan con múltiples caminos y al menos 2 enlaces físicos hacia el núcleo, cumpliendo estrictamente la condición operativa.   
    
    -Carga de Tráfico: Las zonas comerciales y corporativas tienen cables dobles hacia la zona de seguridad. Al agruparlos lógicamente (EtherChannel), aumentaremos el ancho de banda disponible, creando mejores "puntos de acceso" a la red. 

## Dominios de COlision

    En redes con switches puros (sin hubs), cada puerto del switch delimita un único dominio de colisión.

    Por lo tanto, si en la Zona 1 tenemos 60 hosts conectados a puertos FastEthernet individuales, existirán 60 dominios de colisión distintos (más los dominios correspondientes a los puertos troncales entre switches). Esta segmentación micro-física es la adecuada porque elimina las colisiones de red, otorgando ancho de banda dedicado a cada dispositivo de Cayalá y evitando retransmisiones.

## Puertos y Cableado

### Cableado Nucleo (Malla)

Con clable Copper Cross-Over

* SW5_Core hacia SW1_Main 2 cables puertos FastEthernet0/1 y FastEthernet0/2 (Estos dos cables formarán el EtherChannel)
* SW5_Core hacia SW4_Main 2 cables puertos FastEthernet0/3 y FastEthernet0/4
* SW1_Main hacia SW4_Main 1 cable puertos FastEthernet0/24 (será el enlace de respaldo para la topología híbrida)

### Cablear Zonas Secundarias (Estrella)

Con clable Copper Cross-Over

* GigabitEthernet0/1 del SW1_Main hacia el puerto GigabitEthernet0/1 del SW2_Main
* GigabitEthernet0/1 del SW4_Main hacia el puerto GigabitEthernet0/1 del SW3_Main

### Cableado PCs de Prueba

ZONA 1
* PC1 al puerto FastEthernet0/10
* PC2 al puerto FastEthernet0/11
ZONA 2
* PC3 al puerto FastEthernet0/10
* PC4 al puerto FastEthernet0/11
ZONA 3
* PC5 al puerto FastEthernet0/10
* PC6 al puerto FastEthernet0/11
ZONA 4
* PC7 al puerto FastEthernet0/10
* PC8 al puerto FastEthernet0/11
ZONA 5
* PC9 al puerto FastEthernet0/10
* PC10 al puerto FastEthernet0/11

# Fase 3: Segmentación de Capa 2 (VLANs y VTP)

## Configurar el Dominio y Modo VTP

Todos deben operar en modo servidor bajo el mismo dominio de administración para que la base de datos se sincronice correctamente.

```
enable
configure terminal
vtp mode server
vtp domain 202307534
vtp password usac
```
![alt text](image-2.png)

## Crear VLANS

solo en el sw5_core ya configurado el vtp hay que crear las VLANs en un switch y se propagna en el resto de la red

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

show vlan brief
```
![alt text](image.png)
![alt text](image-1.png)

## Configurar Enlaces Troncales y VLAN Nativa

En todos lols switches para que vtp propague las VLANs y el trafico fluya los puertos que interconectan los switches deben ser troncales tener vlan 99 como nativa y dejar solo el trafico necesario.

### SW5_CORE (hacia SW1 y SW4)
El comando encapsulation dot1q es exclusivo y obligatorio en los switches multicapa 3560

```
interface range FastEthernet 0/1-4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
```
![alt text](image-3.png)

### SW1_MAIN 
ZONA 1
Este switch se conecta al núcleo (Fa0/1-2), a la Zona 4 (Fa0/24) y a la Zona 2 (Gi0/1). Sus PCs pertenecen a la VLAN 14.

```
interface range FastEthernet 0/1-2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
```
![alt text](image-4.png)

SW1_MAIN configurar el puerto Fa0/24 (que va hacia el SW4) y el puerto Gi0/1 (que va hacia el SW2).
```
enable
configure terminal
interface range FastEthernet 0/24 , GigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
```

![alt text](image-5.png)

```
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 14
exit
```

![alt text](image-6.png)

### SW2_MAIN
ZONA 2
Este switch se conecta únicamente a la Zona 1 (Gi0/1). Sus PCs pertenecen a la VLAN 24.

```
interface GigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 24
exit
```

![alt text](image-7.png)

### SW3_MAIN
ZONA 3
Este switch se conecta únicamente a la Zona 4 (Gi0/1). Sus PCs pertenecen a la VLAN 34.

```
interface GigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 34
exit
```
![alt text](image-9.png)

### SW4_MAIN

```
interface range FastEthernet 0/3-4 , FastEthernet 0/24 , GigabitEthernet 0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 44
exit
```
![alt text](image-8.png)

### Completar SW5_CORE

configurado los enlaces troncales, solo falta asignar los puertos de las PCs 9 y 10 a la VLAN de seguridad (54).

```
interface range FastEthernet 0/10-11
 switchport mode access
 switchport access vlan 54
exit
```
![alt text](image-10.png)

### A todos lols switches 
Todos los puertos que no tengan cables conectados deben ser enviados a la VLAN 999 por seguridad.

#### SW5_CORE
```
interface range FastEthernet 0/5-9 , FastEthernet 0/12-24 , GigabitEthernet 0/1-2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```
![alt text](image-11.png)

#### SW1_MAIN
```
interface range FastEthernet 0/3-9 , FastEthernet 0/12-23 , GigabitEthernet 0/2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```
![alt text](image-12.png)

#### SW4_MAIN

```
interface range FastEthernet 0/1-2 , FastEthernet 0/5-9 , FastEthernet 0/12-23 , GigabitEthernet 0/2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```
![alt text](image-13.png)

#### SW2_MAIN y SW3_MAIN
```
interface range FastEthernet 0/1-9 , FastEthernet 0/12-24 , GigabitEthernet 0/2
 switchport mode access
 switchport access vlan 999
 shutdown
exit
```
![alt text](image-14.png)
![alt text](image-15.png)

### Comprobar con
show ip interface brief muestra los puertos utilizados levantados y los que no se van a utilizar estan abajo
![alt text](image-16.png)

show vlan brief en el SW2_MAIN o SW3_MAIN. Si se ven las VLANs 14, 24, 34, 44 y 54 listadas, el tráfico ya está segmentado lógicamente.
![alt text](image-17.png)
![alt text](image-18.png)

# Fase 4: Resiliencia y Agregación de Enlaces (STP y EtherChannel)

## Habilitar Rapid PVST
En los 5 switches
implementar Rapid PVST+ en todos los switches para evitar bucles de capa 2

```
enable
configure terminal
spanning-tree mode rapid-pvst
exit
```
![alt text](image-19.png)

## Configurar Root Bridge por Zona
Individual por switch
switch principal de cada zona sea el root bridge para su VLAN correspondiente mediante la configuración explícita de su prioridad.

### En SW1_MAIN (Zona 1)
```
configure terminal
spanning-tree vlan 14 priority 4096
exit
```
![alt text](image-20.png)
### En SW2_MAIN (Zona 2)
```
configure terminal
spanning-tree vlan 24 priority 4096
exit
```
![alt text](image-21.png)
### En SW3_MAIN (Zona 3)
```
configure terminal
spanning-tree vlan 34 priority 4096
exit
```
![alt text](image-22.png)
### En SW4_MAIN (Zona 4)
```
configure terminal
spanning-tree vlan 44 priority 4096
exit
```
![alt text](image-23.png)
### En SW5_CORE (Zona 5)
```
configure terminal
spanning-tree vlan 54 priority 4096
exit
```
![alt text](image-24.png)

## Configurar EtherChannel con LACP
En SW5, SW1 y SW4
el protocolo de negociación obligatorio a utilizar para EtherChannel es LACP (IEEE 802.3ad). Agrupar los enlaces paralelos del núcleo.

### SW5_CORE
```
configure terminal
interface range FastEthernet 0/1-2
 channel-group 1 mode active
exit
interface range FastEthernet 0/3-4
 channel-group 2 mode active
exit
```
![alt text](image-25.png)

### SW1_MAIN (conecta al núcleo en Fa0/1-2)
```
configure terminal
interface range FastEthernet 0/1-2
 channel-group 1 mode active
exit
```
![alt text](image-26.png)

### En SW4_MAIN (conecta al núcleo en Fa0/3-4)
```
configure terminal
interface range FastEthernet 0/3-4
 channel-group 2 mode active
exit
```
![alt text](image-27.png)

## Comprobar
Para verificar que EtherChannel se formó correctamente, puedes ejecutar el comando show etherchannel summary en el SW5_CORE. Se tiene que ver los grupos Po1 y Po2 con el estado (SU) (Layer 2 In-Use) y el protocolo LACP. 

## Problemas y solucion

### SW5_CORE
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
exit

interface range FastEthernet 0/3-4
 channel-group 2 mode active
exit

interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit

interface port-channel 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
```
este funciono
```
configure terminal
interface range FastEthernet 0/1-4
 no shutdown
exit
interface port-channel 1
 no shutdown
exit
interface port-channel 2
 no shutdown
exit
```
### SW1_MAIN
```
configure terminal
no interface port-channel 1

interface range FastEthernet 0/1-2
 no switchport trunk allowed vlan
 no switchport trunk native vlan
 no switchport mode trunk
 no channel-group 1 mode active
 channel-group 1 mode active
exit

interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
```

este funciono
```
configure terminal
interface range FastEthernet 0/1-2
 no shutdown
exit
interface port-channel 1
 no shutdown
exit
```

### SW4_MAIN
```
configure terminal
no interface port-channel 2

interface range FastEthernet 0/3-4
 no switchport trunk allowed vlan
 no switchport trunk native vlan
 no switchport mode trunk
 no channel-group 2 mode active
 channel-group 2 mode active
exit

interface port-channel 2
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 14,24,34,44,54,99
exit
```


este funciono
```
configure terminal
interface range FastEthernet 0/3-4
 no shutdown
exit
interface port-channel 2
 no shutdown
exit
```

### Probar
```
show etherchannel summary
```

# Fase 5: Direccionamiento IP y Verificación

Asignar direcciones IP y su respectivo default gateway (puerta de enlace predeterminada) a todos los hosts de la topología.

## Definir el esquema de subredes 
Diseño de red

Para mantener el orden, se aocia el tercer octeto de la dirección IP con el número de la VLAN utilizando una máscara de subred estándar de 24 bits (255.255.255.0). El default gateway será siempre la primera IP (.1).

* VLAN 14 (Comercial): Red 192.168.14.0 | Gateway 192.168.14.1

* VLAN 24 (Gastronómica): Red 192.168.24.0 | Gateway 192.168.24.1

* VLAN 34 (Residencial): Red 192.168.34.0 | Gateway 192.168.34.1

* VLAN 44 (Corporativa): Red 192.168.44.0 | Gateway 192.168.44.1

* VLAN 54 (Seguridad): Red 192.168.54.0 | Gateway 192.168.54.1

## Asignar las IPs a las PCs

### Zona 1 (Comercial - VLAN 14)

* PC 1: IPv4 Address: 192.168.14.10, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.14.1
* PC 2: IPv4 Address: 192.168.14.11, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.14.1

### Zona 2 (Gastronómica - VLAN 24)

* PC 3: IPv4 Address: 192.168.24.10, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.24.1
* PC 4: IPv4 Address: 192.168.24.11, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.24.1

### Zona 3 (Residencial - VLAN 34)

* PC 5: IPv4 Address: 192.168.34.10, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.34.1
* PC 6: IPv4 Address: 192.168.34.11, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.34.1

### Zona 4 (Corporativa - VLAN 44)

* PC 7: IPv4 Address: 192.168.44.10, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.44.1
* PC 8: IPv4 Address: 192.168.44.11, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.44.1

### Zona 5 (Seguridad - VLAN 54)

* PC 9: IPv4 Address: 192.168.54.10, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.54.1
* PC 10: IPv4 Address: 192.168.54.11, Subnet Mask: 255.255.255.0, Default Gateway: 192.168.54.1 

## habilitar Enrutamiento y crear SVIs

### SW5_CORE

Activar la funcion de router (ip routing) y se le asigna a cada VLAN la dirección IP que configuraste como Default Gateway en las PCs.

```
configure terminal
ip routing

interface vlan 14
 ip address 192.168.14.1 255.255.255.0
 no shutdown
exit

interface vlan 24
 ip address 192.168.24.1 255.255.255.0
 no shutdown
exit

interface vlan 34
 ip address 192.168.34.1 255.255.255.0
 no shutdown
exit

interface vlan 44
 ip address 192.168.44.1 255.255.255.0
 no shutdown
exit

interface vlan 54
 ip address 192.168.54.1 255.255.255.0
 no shutdown
exit
```
## Capturar la tabla de ruteo
En SW5_CORE 

```
show ip route
```
![alt text](image-29.png)

## Verificar conectividad total

Command Prompt de la PC1 hacer el ping hacia la Zona 2

```
ping 192.168.24.10
```
![alt text](image-28.png)
