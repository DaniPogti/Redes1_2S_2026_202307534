# CENTRO DE DATOS AREA 1
Corazón de la red y la granja de servidores
## CONEXIONES

SRV_1 (FastEthernet0) a SW_ACCESO_SRV (FastEthernet0/1).

SRV_2 (FastEthernet0) a SW_ACCESO_SRV (FastEthernet0/2).

SRV_3 (FastEthernet0) a SW_ACCESO_SRV (FastEthernet0/3).

SRV_4 (FastEthernet0) a SW_ACCESO_SRV (FastEthernet0/4).

Desde SW_ACCESO_SRV (GigabitEthernet0/1) hasta SW_CORE (GigabitEthernet1/0/1).

Desde SW_ACCESO_SRV (GigabitEthernet0/2) hasta SW_CORE (GigabitEthernet1/0/2).

# CENTRO INVESTIGACION Y DESARROLLO I+D AREA 2
Alta disponibilidad en forma de anillo/triángulo y mayor ancho de banda.

## CONEXIONES

De SW_ID_DIST (FastEthernet0/23) a SW_ID_ALA_A (FastEthernet0/23).

De SW_ID_DIST (FastEthernet0/24) a SW_ID_ALA_B (FastEthernet0/24).

De SW_ID_ALA_A (FastEthernet0/22) a SW_ID_ALA_B (FastEthernet0/22).

Conecta 4 PCs a los puertos FastEthernet 1 al 4 de SW_ID_ALA_A, y las otras 4 PCs a los puertos 1 al 4 de SW_ID_ALA_B.

Dos Cables de Cobre Directo para unir SW_ID_DIST con el SW_CORE formando otro EtherChannel LACP para multiplicar la capacidad:  

Cable 1: De SW_ID_DIST (Gigabit0/1) a SW_CORE (Gigabit1/1/3).
Cable 2: De SW_ID_DIST (Gigabit0/2) a SW_CORE (Gigabit1/1/4).

# EDIFICIO CORPORATIVO AREA 3
Alberga empleados y visitantes, separados físicamente en dos alas.

## CONEXIONES

Para que las laptops se conecten al AP con módulo "WPC300N" inalámbrico

De SW_CORP_DIST (FastEthernet0/1) a SW_CORP_ALA1 (FastEthernet0/1).
De SW_CORP_DIST (FastEthernet0/2) a SW_CORP_ALA2 (FastEthernet0/1).
De SW_CORP_ALA1 (FastEthernet0/24) a SW_CORP_ALA2 (FastEthernet0/24).

Cable directo del AP_VISITANTES (Port 0) a SW_CORP_ALA1 (FastEthernet0/10).

Cable directo para conectar 2 PCs de Gerencia a los puertos Fa0/2 y Fa0/3 del Ala 1.

Cable directo para conectar las otras 2 PCs a los puertos Fa0/2 y Fa0/3 del Ala 2.

Enlace al Core: Cable de Cobre Directo de SW_CORP_DIST (Gigabit0/1) a SW_CORE (Gigabit1/0/5).

# PLANTA DE PRODUCCION LEGACY AREA 4
Simular tecnología antigua con un dominio de colisión enorme.

## CONEXIONES

Usa Cable de Cobre Cruzado para conectar el HUB_LEGACY (Port 0) al SW_PROD_ACC(FastEthernet0/1).

Cobre Directo para conectar las 3 máquinas a los puertos restantes del HUB_LEGACY

Enlace al Core: Cable de Cobre Directo de SW_PROD_ACC (Gigabit0/1) a SW_CORE (Gigabit1/0/6).

# Configuraciones 

## SW_CORE

```
enable
configure terminal
hostname SW_CORE
vtp mode server
vtp domain Smart_3
vtp password proyecto12S2026
```

### Crear las VLANs SW_CORE
VLANs terminen en tu último dígito de carnet, que es el 4

Cambiar la VLAN nativa de todos los enlaces troncales del campus a la VLAN 9X

```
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
do show vlan brief
```

![alt text](image.png)

### Configurar los Enlaces Troncales del SW_CORE
Para que las VLANs viajen hacia los otros edificios, los puertos del SW_CORE que conectan a los demás switches deben convertirse en Trunks Troncales.

configurar los puertos Gigabit

```
interface range GigabitEthernet 1/0/1 - 6
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 94
exit
```

![alt text](image-1.png)

## SW_ACCESO_SRV

```
enable
configure terminal
hostname SW_ACCESO_SRV
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface range GigabitEthernet 0/1 - 2
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-2.png)

## SW_ID_DIST

```
enable
configure terminal
hostname SW_ID_DIST
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface range GigabitEthernet 0/1 - 2
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-3.png)

## SW_CORP_DIST

```
enable
configure terminal
hostname SW_CORP_DIST
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface GigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-4.png)

## SW_PROD_ACC

```
enable
configure terminal
hostname SW_PROD_ACC
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface GigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-5.png)

## SW_ID_DIST 

Configurar los puertos del switch de distribución que apuntan hacia las alas.

```
configure terminal
interface range FastEthernet 0/23 - 24
switchport mode trunk
switchport trunk native vlan 94
exit
```

## SW_ID_ALA_A

```
enable
configure terminal
hostname SW_ID_ALA_A
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface FastEthernet 0/23
switchport mode trunk
switchport trunk native vlan 94
interface FastEthernet 0/22
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-6.png)

## SW_ID_ALA_B

```
enable
configure terminal
hostname SW_ID_ALA_B
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface FastEthernet 0/24
switchport mode trunk
switchport trunk native vlan 94
interface FastEthernet 0/22
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-7.png)

## SW_CORP_DIST

conectar el switch de distribución con sus dos alas.

```
enable
configure terminal
interface range FastEthernet 0/1 - 2
switchport mode trunk
switchport trunk native vlan 94
exit
```

![alt text](image-8.png)

## SW_CORP_ALA1

```
enable
configure terminal
hostname SW_CORP_ALA1
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface FastEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
interface FastEthernet 0/24
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-9.png)

## SW_CORP_ALA2

```
enable
configure terminal
hostname SW_CORP_ALA2
vtp mode client
vtp domain Smart_3
vtp password proyecto12S2026
interface FastEthernet 0/1
switchport mode trunk
switchport trunk native vlan 94
interface FastEthernet 0/24
switchport mode trunk
switchport trunk native vlan 94
exit
exit
```

![alt text](image-10.png)

### Comprobar Alas
En cada Switch de las Alas del Area 3 y 2 colocar
```
enable
show vlan brief
show interfaces trunk
```

![alt text](image-11.png)

# Asignacion Puertos de Acceso 
Tomar los puertos de los switches donde se conecto los dispositivos finales (PCs, Servidores, Hub y AP) y meterlos dentro de sus respectivas VLANs.

Los 4 servidores deben pertenecer a la VLAN 44 (Servidores)

## SW_ACCESO_SRV

```
enable
configure terminal
interface range FastEthernet 0/1 - 4
switchport mode access
switchport access vlan 44
exit
exit
```

![alt text](image-12.png)

## SW_ID_ALA_A

```
configure terminal
interface range FastEthernet 0/1 - 4
switchport mode access
switchport access vlan 24
exit
exit
```

![alt text](image-13.png)

## SW_ID_ALA_B

```
configure terminal
interface range FastEthernet 0/1 - 4
switchport mode access
switchport access vlan 24
exit
exit
```

![alt text](image-14.png)

## SW_CORP_ALA1

```
configure terminal
interface range FastEthernet 0/2 - 3
switchport mode access
switchport access vlan 14
interface FastEthernet 0/10
switchport mode access
switchport access vlan 54
exit
exit
```
![alt text](image-15.png)

## SW_CORP_ALA2

```
configure terminal
interface range FastEthernet 0/2 - 3
switchport mode access
switchport access vlan 14
exit
exit
```
![alt text](image-16.png)

## SW_PROD_ACC

```
configure terminal
interface FastEthernet 0/1
switchport mode access
switchport access vlan 34
exit
exit
```

![alt text](image-17.png)

### Comprobar

En la tabla derecha del nombre de la VLAN listado los puertos que se asignaron (Fa0/2, Fa0/3). Esto significa que esos puertos ya son exclusivos de esa red.

```
show vlan brief
```

![alt text](image-18.png)

# EtherChannel, Spanning Tree y Seguridad Fase 4

LACP para la agregación de enlaces y PVST para el protocolo Spanning Tree

Dos lugares donde se puso doble cable para aumentar el ancho de banda y tener redundancia: del Servidor al Core, y de I+D al Core. Se amarrar esos cables para que funcionen como una sola súper autopista usando LACP

Importante: Crear primero la interfaz virtual (port-channel), configurarla como troncal con su VLAN nativa, y hasta el final meter los puertos físicos al grupo.

## Configuración de EtherChannel (LACP)
## Enlace 1: Core a Servidores (Grupo 1)
## SW_CORE

```
enable
configure terminal
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 1/0/1 - 2
channel-group 1 mode active
no shutdown
exit
exit
```
La palabra active es la que le dice al switch que use el protocolo LACP obligatoriamente
![alt text](image-29.png)

## SW_ACCESO_SRV

```
enable
configure terminal
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 0/1 - 2
channel-group 1 mode active
no shutdown
exit
exit
```
![alt text](image-30.png)

## Enlace 2: Core a Centro I+D (Grupo 2)

## SW_CORE
```
enable
configure terminal
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 1/0/3 - 4
channel-group 2 mode active
no shutdown
exit
exit
```

![alt text](image-31.png)

## SW_ID_DIST

```
enable
configure terminal
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 94
exit
interface range GigabitEthernet 0/1 - 2
channel-group 2 mode active
no shutdown
exit
exit
```

![alt text](image-32.png)

## Spanning Tree (PVST) y Root Bridge

Justificacion: Se eligió el SW_CORE como Root Bridge para todas las VLANs porque es el equipo multicapa central y el que tiene mayor capacidad de procesamiento. De esta forma, aseguramos que el tráfico de todos los edificios fluya de la manera más directa y óptima hacia los servidores sin dar rodeos innecesarios

## SW_CORE
```
enable
configure terminal
spanning-tree mode pvst
spanning-tree vlan 14,24,34,44,54,94 root primary
exit
exit
```
![alt text](image-33.png)

## Seguridad Básica (Banner MOTD)
Mensaje del día exigido en los switches de distribución.

## SW_ID_DIST

Ahora configurar un mensaje del día MOTD en todos los switches de distribución con el formato: Acceso Restringido - TechPark_[carnet].
Los switches de distribución en la red son los que reparten hacia las alas.

```
enable
configure terminal
banner motd #Acceso Restringido - TechPark_202307534#
exit
exit
```
![alt text](image-34.png)

## SW_CORP_DIST

```
enable
configure terminal
banner motd #Acceso Restringido - TechPark_202307534#
exit
exit
```
![alt text](image-35.png)

NOta: Los símbolos # al principio y al final solo sirven para indicarle al switch dónde empieza y dónde termina el mensaje, no se verán en la pantalla


## Evidencia 

Tienen que salir dos grupos Po1 y Po2. A la par debe decir (SU) que significa Layer 2 e In Use, y en protocolo debe decir LACP.
```
show etherchannel summary
```
![alt text](image-36.png)

Se tiene que ver la informacion de las VLANs. En la sección de cada VLAN (ej. VLAN0014) debe decir claramente la frase: This bridge is the root.
```
show spanning-tree
```


## correccion de errores si la coneccion falla en SW_CORE

SW_CORE
```
configure terminal
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 94
exit
```

SW_ACCESO_SRV
```
enable
configure terminal
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
exit
```

SW_ID_DIST
```
enable
configure terminal
interface port-channel 2
switchport mode trunk
switchport trunk native vlan 94
exit
```

### reiniciar 

```
SW_CORE
enable
configure terminal
interface range GigabitEthernet 1/0/1 - 4
shutdown
no shutdown
exit
exit
```

SW_ACCESO_SRV
```
enable
configure terminal
interface range GigabitEthernet 0/1 - 2
shutdown
no shutdown
exit
exit
```

SW_ID_DIST
```
enable
configure terminal
interface range GigabitEthernet 0/1 - 2
shutdown
no shutdown
exit
exit
```

### Solucion definitiva

#### SW_CORE

```
enable
configure terminal
! 1. Sacamos los puertos del grupo y borramos el grupo fallido
interface range GigabitEthernet 1/0/1 - 2
no channel-group
exit
no interface port-channel 1

! 2. Creamos el grupo vacío y lo preparamos PRIMERO
interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
exit

! 3. Metemos los cables y los encendemos
interface range GigabitEthernet 1/0/1 - 2
channel-group 1 mode active
no shutdown
exit
exit
```

#### SW_ACCESO_SRV

```
enable
configure terminal
interface range GigabitEthernet 0/1 - 2
no channel-group
exit
no interface port-channel 1

interface port-channel 1
switchport mode trunk
switchport trunk native vlan 94
exit

interface range GigabitEthernet 0/1 - 2
channel-group 1 mode active
no shutdown
exit
exit
```

# 5 Analisis de tramas

## Preparar el Modo Simulación y el Filtro

Ir a la esquina inferior derecha de Packet Tracer y hacer clic en el ícono del cronómetro (o presionar Shift + S) para pasar de Realtime a Simulation. En el panel de Simulación, hacer clic en el botón Edit Filters. Desmarcar la casilla Show All/None para limpiar todo, ir a la pestaña Misc y marcar únicamente las casillas STP y VTP. Cerrar esa ventanita.

## Capturar y guardar la trama STP

Hacer clic en el botón de Play (o la flecha de Capture/Forward). Se van a ver sobres de colores viajando. Hacer clic en un sobre de STP. Ir a la pestaña Inbound PDU Details. Ver el bloque STP BPDU. 

![alt text](image-37.png)
![alt text](image-38.png)

## Forzar una actualización VTP

A diferencia de STP que envía paquetes todo el tiempo, VTP solo envía paquetes cuando hay un cambio en las VLANs. Se tiene que forzar un sobre VTP y poder capturarlo, entra a la consola del SW_CORE y crear una VLAN de prueba rápida y borrarla:

```
configure terminal
vlan 999
no vlan 999
exit
```

## Detener simulacion 

Clic en el reloj de la esquina inferior derecha (o presionar Shift + R) para regresar al modo Realtime.

# 6 Configuracion del enrutamiento y las direcciones IP
Tabla de IPs específica, uso un esquema estándar usando el número de cada VLAN (por ejemplo, 192.168.14.0/24 para la VLAN 14).

## Activar el Core 
los switches Multicapa vienen con la función de router apagada. 

### SW_CORE

```
enable
configure terminal
ip routing
```
ip routing que permite que las VLANs se comuniquen entre ellas

## Crear las Puertas de Enlace (Gateways)
Dar una dirección IP al Core en cada VLAN. Esta IP será el Default Gateway (Puerta de enlace) de las PCs y servidores.

### SW_CORE

```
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
exit
```

## Asignar IPs a los Dispositivos Finales

ir a cada PC y Servidor en Packet Tracer (clic en la PC > pestaña Desktop > IP Configuration) y ponerles sus datos según el área:

### Area 1 centro de datos (VLAN 44 - Servidores)
Formato Dispositivo Direccion IP (IPv4 Address)
Default Gateway: 192.168.44.1

- SRV_1	192.168.44.10
- SRV_2	192.168.44.11
- SRV_3	192.168.44.12   
- SRV_4	192.168.44.13

### Area 2 Centro I+D (VLAN 14 - Investigacion)

Default Gateway: 192.168.24.1

- PC_ID_1	192.168.24.10
- PC_ID_2	192.168.24.11
- PC_ID_3	192.168.24.12
- PC_ID_4	192.168.24.13
- PC_ID_5	192.168.24.14
- PC_ID_6	192.168.24.15
- PC_ID_7	192.168.24.16
- PC_ID_8	192.168.24.17

### Edificio Corporativo
Esta área tiene dos redes distintas Gerencia y Visitantes por lo que llevan Gateways diferentes.

#### Gerencia (VLAN 14)
Default Gateway: 192.168.14.1

- PC8  192.168.14.10 Ala 1
- PC9  192.168.14.11 Ala 1
- PC10 192.168.14.12 Ala 2
- PC11 192.168.14.13 Ala 2

#### Visitantes (VLAN 54)
Default Gateway: 192.168.54.1
Las laptops deben tener el módulo inalámbrico "WPC300N" encendido y conectadas al Access Point

- Laptop0	192.168.54.10
- Laptop1	192.168.54.11


### Area 4 Plnata de Produccion (VLAN 34)

Default Gateway: 192.168.34.1

- PC-PT MAQ_1 192.168.34.10
- PC-PT MAQ_2 192.168.34.11
- PC-PT MAQ_3 192.168.34.12

## Pruebas

Desde un dispositivo
```
ping 192.168.44.10
ping ip del dispositivo
```