# Informe de Desarrollo - Práctica 1 Redes de Computadoras 1
**Universidad de San Carlos de Guatemala USAC**
**Facultad de Ingeniería - Ingeniería en Ciencias y Sistemas**
**Estudiante:** Daniel Portillo

## Proceso de Diseño y Análisis
El desarrollo del diseño para la infraestructura de QuetzalDev S.A. inició con una evaluación del plano base y sus medidas 28m x 21m. La primera fase fue distribuir los 48 dispositivos finales requeridos asegurando que las áreas de alta carga como Capacitación y Diseño mantuvieran espacios adecuados. Una vez consolidadas las áreas de trabajo, procedí a establecer el centro neurálgico de la red. 

## Retos de Planificación Física
El principal reto al interpretar el plano fue la ubicación del Cuarto de Telecomunicaciones MDF. El enunciado exigía centralidad respecto a todos los puntos de red, lo que sugería ubicarlo cerca del área de Dirección General. Sin embargo, el plano proporcionaba un espacio llamado Data Center en el extremo sureste. 
Opté por ubicar el MDF en el Data Center. El desafío geométrico se superó al realizar el cálculo de distancias: el punto más alejado Recepción, se encuentra a menos de 40 metros de distancia enrutando por pasillos, lo cual respeta ampliamente los 90 metros máximos permitidos por las normativas para el cobre UTP. Priorizar el Data Center garantiza mejores condiciones térmicas y de seguridad física que un armario intermedio en un pasillo.

## Criterios de Selección: Topologías y Equipo Activo
Para la red departamental, se seleccionó la **Topología en Estrella**. Este criterio se basó estrictamente en la mantenibilidad y la contención de dominios de fallo: en un entorno corporativo, un corte de cable no debe aislar a todo un departamento. En cuanto al equipo activo, la regla de negocio indicaba igualar o superar la capacidad del patch panel; al contabilizar 48 nodos, fue indispensable dimensionar el core con un Switch Principal de 48 puertos y segmentar la capa de acceso mediante switches departamentales menores, lo que reduce la cantidad de cables largos home runs que cruzan todo el edificio.

## Justificación del Medio Utilizado en el Cableado Troncal
La selección del medio físico fue una decisión de rendimiento vs. costo. Para el cableado horizontal, UTP Cat 6 es el estándar de facto para Gigabit a escritorios. Sin embargo, para el cableado troncal (MDF a switches departamentales), la decisión radicó entre fibra óptica y UTP de alta capacidad. 
Seleccioné **UTP Categoría 6A**. La justificación se fundamenta en las distancias, al no superar los 50 metros en el enlace más lejano, Cat 6A garantiza los 10 Gbps necesarios para soportar la agregación de tráfico de los switches departamentales hacia el MDF. Esto evita el costo sobredimensionado de transceptores de fibra óptica y fusiones, cumpliendo con las expectativas de escalabilidad y presupuesto de una empresa como QuetzalDev S.A.
