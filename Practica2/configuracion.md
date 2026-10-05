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


# Fase 3: 
# Fase 4: 
# Fase 5: 
# Fase 6: 