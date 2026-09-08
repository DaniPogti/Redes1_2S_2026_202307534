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

# EtherChannel, Spanning Tree y Seguridad

LACP para la agregación de enlaces y PVST para el protocolo Spanning Tree