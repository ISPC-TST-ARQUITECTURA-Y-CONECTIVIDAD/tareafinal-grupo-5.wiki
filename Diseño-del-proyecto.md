## Diseño del proyecto

En esta sección, se abordará el diseño general del proyecto GPS Tracker, incluyendo la arquitectura y los componentes principales. Cabe mencionar que en este proyecto no se incluye un diseño de interfaz de usuario personalizado, ya que se utilizarán aplicaciones existentes para visualizar los datos.

El diseño del proyecto se basa en los siguientes aspectos:

1. **Arquitectura del sistema:** El sistema consta de los siguientes elementos:
   - Dispositivo GPS Tracker basado en ESP32: Se encarga de recopilar los datos de ubicación utilizando el módulo GPS y transmitirlos a través de la red.
   - Broker MQTT: Actúa como intermediario entre el dispositivo GPS Tracker y las aplicaciones de visualización.
   - Aplicación de visualización: Se utiliza una aplicación existente en un smartphone o tablet para recibir los datos de ubicación y mostrarlos en forma de mapa o información geográfica.

2. **Funcionamiento del sistema:** El ESP32 configurado como GPS Tracker recopila los datos de ubicación del módulo GPS. Luego, utiliza el protocolo MQTT para publicar los datos en el broker MQTT. La aplicación de visualización se suscribe al broker MQTT y recibe los datos de ubicación del dispositivo GPS Tracker. La aplicación muestra los datos en tiempo real en forma de mapa o información geográfica, brindando así la visualización de la ubicación en un dispositivo móvil.

3. **Selección de aplicaciones existentes:** En este proyecto, se eligen aplicaciones existentes para la visualización de los datos de ubicación. Esto proporciona una solución rápida y conveniente, evitando la necesidad de desarrollar una interfaz de usuario personalizada. Algunas aplicaciones populares para visualizar datos de ubicación incluyen Google Maps, MapQuest y OpenStreetMap.

Recuerda que el diseño del proyecto se centra principalmente en la comunicación entre el dispositivo GPS Tracker, el broker MQTT y las aplicaciones de visualización existentes. La ausencia de un diseño de interfaz de usuario personalizado se compensa utilizando aplicaciones ya desarrolladas que ofrecen funcionalidades de visualización de mapas y datos geográficos.

[<-- Volver al Home](HOME)

Continúa explorando las secciones siguientes para obtener más información sobre la simulación del GPS Tracker, la conexión de dispositivos y el desarrollo del código fuente.
