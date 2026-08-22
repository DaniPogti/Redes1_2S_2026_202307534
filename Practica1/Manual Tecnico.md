# Manual Técnico - Infraestructura de Red QuetzalDev S.A.
**Universidad de San Carlos de Guatemala USAC**

**Facultad de Ingeniería - Ingeniería en Ciencias y Sistemas**

**Curso: Redes de Computadoras 1**

**Estudiante:** Daniel Alejandro Portillo García 202307534

---

A continuación se presenta la documentación técnica para la implementación de la infraestructura física Capa 1 del edificio corporativo QuetzalDev S.A.

## 1. Inventario de equipos y Presupuesto estimado
Se ha optado por trabajar con un proveedor/integrador externo para la compra e instalación. Esto garantiza la certificación de los nodos y reduce riesgos de fallos en Capa 1.

| Ítem | Cantidad | Descripción (Inventario) | Costo Unitario (USD) | Costo Total (USD) |
| :--- | :--- | :--- | :--- | :--- |
| **Rack de Piso** | 1 | Rack abierto de 42U para MDF en Data Center. | $250.00 | $250.00 |
| **Switch Principal** | 1 | Switch Gigabit de 48 puertos (Capa 2/3). | $400.00 | $400.00 |
| **Patch Panel** | 2 | Patch Panel Cat 6 de 24 puertos (Total 48 puertos). | $60.00 | $120.00 |
| **Switches Departamento** | 7 | Switches Gigabit (Distribuidos: 8 a 24 puertos según área). | $80.00 | $560.00 |
| **Bobina UTP Cat 6** | 1 | 305m para cableado horizontal. | $120.00 | $120.00 |
| **Bobina UTP Cat 6A**| 1 | 305m para cableado troncal. | $150.00 | $150.00 |
| **Tomas de Red** | 48 | Nodos de red RJ45 Hembra (distribuidos en tomas dobles/unitarias). | $5.00 | $240.00 |
| **UPS** | 1 | UPS de 1 kVA (1000 VA) para respaldo del MDF. | $180.00 | $180.00 |
| **Canalización** | Lote | Tramos de escalerilla metálica abierta. | $300.00 | $300.00 |
| **TOTAL ESTIMADO** | | | | **$2,320.00** |

## 2. Justificación de la ubicación del cuarto de telecomunicaciones (MDF)
El MDF se ubicó dentro del **Data Center** con un espacio de 4m x 7m. Aunque no pueda representa el centro geométrico exacto del edificio, centraliza la seguridad física, aprovecha el enfriamiento dedicado y estructura la administración de red. Dado que el edificio mide 28m x 21m, la distancia desde este punto hacia el extremo más lejano (Recepción) ronda los 35-40 metros, manteniéndose muy por debajo del límite de 90 metros estipulado por el estándar TIA/EIA-568 para atenuación de señal. Sin contar con el hecho de evitar obstruciones entre de partamentos. 

## 3. Justificación de la topología física seleccionada por cada departamento
Para todos los departamentos se seleccionó la topología física en **Estrella**.
*   **Justificación:** Esta topología concentra las conexiones en el switch de cada departamento, soportando eficientemente el **número de hosts** proyectado (hasta 10 nodos por área). En términos de tolerancia a fallos, si un cable horizontal se daña, solo afecta a un host individual, manteniendo intacta la **criticidad del segmento** para el resto de los usuarios del departamento. Además, facilita la escalabilidad permitiendo agregar nuevos nodos al switch sin interrumpir el servicio, logrando un balance óptimo de costo y beneficio frente a opciones como la malla que es demasiado costosa para terminales o el bus que es vieja y propensa a colisiones.

## 4. Tabla con el tipo y categoría de cable utilizado por segmento
| Segmento de Red | Medio y Categoría Seleccionada | Justificación Técnica |
| :--- | :--- | :--- |
| **Cableado Horizontal** Switch Departamento a PC/Toma | UTP Categoría 6 | Soporta velocidades Gigabit (1 Gbps) a 100m. Es el estándar económico e ideal para el ancho de banda que requieren las estaciones de trabajo modernas y tareas cotidianas. |
| **Cableado Troncal** MDF a Switches Departamentos | UTP Categoría 6A | Soporta hasta 10 Gbps a 100m. Previene cuellos de botella asegurando que el *uplink* soporte el tráfico agregado de todo el departamento hacia el switch core. |

## 5. Tabla de distancias estimadas de cableado horizontal y cálculo de bobinas

| Segmento / Departamento | Distancia Promedio Troncal | Cableado Horizontal (Nodos x 5m) | Total Estimado por Área |
| :--- | :--- | :--- | :--- |
| Data Center | 2 m | 3 nodos (15 m) | 17 m |
| Backend | 10 m | 7 nodos (35 m) | 45 m |
| Dirección General | 16 m | 4 nodos (20 m) | 36 m |
| Sala de Capacitación | 15 m | 10 nodos (50 m) | 65 m |
| Diseño e Innovación | 22 m | 8 nodos (40 m) | 62 m |
| Legal | 20 m | 4 nodos (20 m) | 40 m |
| Recursos Humanos | 26 m | 8 nodos (40 m) | 66 m |
| Recepción | 32 m | 4 nodos (20 m) | 52 m |
| **Total Calculado** | 143 m de Cat 6A | 240 m de Cat 6 | 383 m |

**Cálculo de Bobinas:** Sumando un margen de holgura del 10% por caídas y giros, se requieren aprox. 421 metros totales. Al usar bobinas estándar de 305 metros, se requiere **1 bobina de Cat 6** y **1 bobina de Cat 6A**.

## 6. Justificación de equipo activo y dimensionamiento
*   **Patch Panel y Switch Principal (MDF):** La red exige conectar 42 computadoras y 6 servidores (48 nodos totales). Por lo tanto, el Patch Panel del edificio se dimensionó a **48 puertos** (utilizando dos paneles de 24). Obligatoriamente, se requiere un **Switch Principal de 48 puertos** para lograr un mapeo 1:1, asegurando que cada nodo tenga un puerto de conmutación disponible.
*   **Switches Departamentales:** Actúan como dispositivos de acceso en Capa 2 para agregar el tráfico de los usuarios finales y enviarlo por un único enlace troncal al MDF, minimizando el número de cables largos por todo el edificio.

## 7. Justificación del medio de transmisión para cableado troncal
El cableado troncal utiliza cobre **UTP Cat 6A** en lugar de Fibra Óptica. Dado que la distancia máxima en el edificio es de ~35 metros, Cat 6A es capaz de entregar 10 Gbps completos sin atenuación crítica, resultando mucho más económico en costo de cable y en la compra de transceptores SFP para los switches, manteniendo una alta escalabilidad.

## 8. Justificación del tipo de canalización
Se definió el uso de **escalerilla metálica abierta** instalada sobre el cielo falso. Este medio permite una óptima circulación de aire, vital para disipar el calor generado por grandes mazos de cables (especialmente si a futuro se usa PoE), y facilita el mantenimiento y el tendido de nuevas líneas en comparación con la tubería cerrada.

## 9. Justificación del tipo de rack o gabinete para el MDF
Se propuso un **Rack de Piso de 42U** abierto. Se justifica porque el MDF está dentro de un Data Center (área de acceso controlado), por lo que no requiere la seguridad de un gabinete cerrado de pared. El rack de piso soportará sin problemas el peso del switch principal, los patch panels, los organizadores de cables, el UPS y deja unidades disponibles para los servidores físicos de la empresa.

## 10. Estimación del consumo eléctrico y capacidad de UPS
El consumo estimado del equipo activo (red) es el siguiente:
*   1 Switch Principal (48 puertos): ~150 W
*   8 Switches departamentales (sin PoE fuerte): ~20 W c/u = 160 W
*   Total estimado: 310 Watts.
Se requiere un **UPS de 1000 VA (1 kVA)**, que proporciona alrededor de 600W a 800W reales, otorgando un factor de seguridad del 200% y garantizando un tiempo de autonomía de 20 a 30 minutos para la red ante cortes comerciales.

## 11. Enlaces, Straight-Through/Crossover y Disposición de pines
Se utilizará principalmente el estándar **T568B** de manera uniforme, aplicando cableado cruzado únicamente en interconexiones específicas sin Auto-MDIX.

**Tabla indicando tipo de enlace:**
| Origen | Destino | Tipo de Cable | Justificación Técnica |
| :--- | :--- | :--- | :--- |
| PC/Laptop/Servidor | Toma de pared / Switch | **Straight-through** | Conexión estándar entre dispositivos que operan en diferentes capas del modelo OSI (Capa end-device a Capa 2). Ambos extremos usan T568B. |
| Switch Depto (Legacy) | Patch Panel (Switch MDF) | **Crossover (Cruzado)** | Requerido normativamente al interconectar dos dispositivos de la misma capa (Switch a Switch) en caso de que los puertos carezcan o tengan deshabilitada la función Auto-MDIX. Un extremo usa T568A y el otro T568B. |

**Disposición de pines (Documentación de Capa 1):**
Para el cable **Straight-Through**, ambos extremos llevarán la configuración T568B. Para armar el cable **Crossover**, un extremo se ponchará con la norma T568A y el otro con la norma T568B.

| Pin | T568B (Extremo estándar) | T568A (Extremo secundario para Crossover) |
| :--- | :--- | :--- |
| 1 | Blanco/Naranja | Blanco/Verde |
| 2 | Naranja | Verde |
| 3 | Blanco/Verde | Blanco/Naranja |
| 4 | Azul | Azul |
| 5 | Blanco/Azul | Blanco/Azul |
| 6 | Verde | Naranja |
| 7 | Blanco/Marrón | Blanco/Marrón |
| 8 | Marrón | Marrón |

## 12. Tabla de etiquetado de cables

| Segmento | Etiqueta en Extremo A | Etiqueta en Extremo B | Descripción |
| :--- | :--- | :--- | :--- |
| Troncal | MDF-Recursos_Humanos | MDF-Recursos_Humanos | Enlace desde Switch Principal a Switch RRHH |
| Troncal | MDF-Backend | MDF-Backend | Enlace desde Switch Principal a Switch Backend |
| Horizontal| Recursos_Humanos-PR01 | Recursos_Humanos-PR01 | PC 1 en RRHH a Switch de RRHH |
| Horizontal| Recursos_Humanos-PR02 | Recursos_Humanos-PR02 | PC 2 en RRHH a Switch de RRHH |
| Horizontal| Backend-PR01 | Backend-PR01 | PC 1 en Backend a Switch Backend |

## 13. Comparación con el estándar TIA/EIA-606
Nuestro diseño emplea un esquema simplificado (`[Área]-[PR]`), frente al robusto estándar TIA/EIA-606.

**Dos diferencias concretas:**
1.  **Granularidad del Identificador:** TIA/EIA-606 exige un formato alfanumérico que detalla [Edificio]-[Piso]-[Cuarto de Telecomunicaciones]-[Rack]-[PatchPanel]-[Puerto] (ej. `01-1A-R1-PP2-24`). Nuestro esquema carece de esta jerarquía.
2.  **Codificación por Colores:** La norma 606 obliga a usar colores físicos en los campos de terminación (ej. Naranja para demarcación, Azul para cableado horizontal). Nuestro esquema no exige colorimetría.

**Justificación de uso del estándar completo:** En un entorno real corporativo, el estándar TIA-606 permite a cualquier técnico solucionar fallos de forma agnóstica. Si un usuario reporta caída, el técnico lee la etiqueta en la pared y sabe exactamente a qué rack y puerto del MDF ir, reduciendo el tiempo de inactividad, en lugar de tener que "adivinar" o rastrear el cable manualmente como ocurriría en esquemas no estandarizados.

## 14. Descripción del flujo de conexión End-to-End
El recorrido de la señal en Capa 1 desde un nodo hasta el Core es el siguiente:
1.  La NIC (Tarjeta de red) de la computadora del usuario se conecta vía un *patch cord* UTP a la **toma de red física (Faceplate)** en la pared.
2.  Por detrás de la toma de pared (Jack RJ45 ponchado), la señal viaja por el **cableado horizontal** (sólido) a través de la escalerilla en el techo.
3.  Este cable aterriza y se conecta al **Switch de acceso del Departamento**.
4.  El switch departamental agrega el tráfico y lo empuja por su puerto de *uplink* a través del **cableado troncal** (Cat 6A).
5.  El troncal viaja por el pasillo central y entra al Data Center, finalizando ponchado en la parte trasera del **Patch Panel** del MDF.
6.  Un *patch cord* corto conecta el puerto frontal del Patch Panel hacia un puerto del **Switch Principal**, integrando finalmente al usuario a la red central de QuetzalDev S.A.
