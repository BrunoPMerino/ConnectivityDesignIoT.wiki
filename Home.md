# Diseño y Validación de Conectividad IoT  
## Sistema de Monitoreo de Calidad del Aire – Sabana Centro

---

## 1. Introducción

La calidad del aire representa un problema crítico de salud pública, especialmente debido a la exposición a material particulado fino (PM2.5) y gases contaminantes.

Este proyecto propone un sistema distribuido basado en IoT para el monitoreo de la calidad del aire en tiempo real, permitiendo la recolección, procesamiento y visualización de datos mediante nodos sensores interconectados.

El objetivo de este documento es diseñar y validar el componente de conectividad del sistema, asegurando una comunicación confiable entre los dispositivos mediante principios de redes IoT.

---

## 2. Diseño de la Conectividad

### 2.1 Arquitectura del Sistema

El sistema está compuesto por múltiples nodos sensores equipados con sensores ambientales, incluyendo PM2.5, gas (MQ135) y variables ambientales como temperatura, humedad y presión (BME280).

Estos nodos se interconectan a través de una red de sensores inalámbrica (WSN) utilizando tecnología WiFi.

Cada nodo transmite los datos a un servidor IoT central a través de un router que actúa como gateway. El servidor es responsable de procesar, almacenar y visualizar los datos recolectados.

Esta arquitectura permite un sistema distribuido, escalable y eficiente para el monitoreo ambiental.

---

### 2.2 Tipo de Red

Se seleccionó una red de sensores inalámbrica (WSN) debido a sus ventajas:

- Flexibilidad en la instalación  
- Escalabilidad del sistema  
- Reducción del cableado  

La tecnología WiFi fue elegida porque:

- Permite comunicación inalámbrica estable  
- Facilita la integración con redes existentes  
- Soporta transmisión de datos en tiempo real  

---

### 2.3 Flujo de Datos

El sistema sigue el siguiente flujo de datos:

1. Los nodos sensores capturan datos ambientales (PM2.5, gases, temperatura, humedad y presión).
2. Los datos se transmiten vía WiFi al router (gateway).
3. El router envía la información al servidor IoT.
4. El servidor procesa, almacena y permite la visualización de los datos.

Este flujo garantiza monitoreo en tiempo real y una gestión eficiente de la información.

---

### 2.4 Protocolos de Red

El sistema utiliza múltiples protocolos de comunicación:

- **WiFi**: Permite la comunicación inalámbrica entre dispositivos  
- **IP (Internet Protocol)**: Proporciona direccionamiento y enrutamiento  
- **MQTT**: Gestiona el intercambio eficiente de datos en el sistema IoT  

---

### 2.5 Implementación de MQTT

MQTT (Message Queuing Telemetry Transport) fue seleccionado como protocolo principal de comunicación debido a su eficiencia en entornos IoT.

#### ¿Por qué MQTT?

- Bajo consumo de ancho de banda  
- Ideal para dispositivos con recursos limitados  
- Modelo de comunicación publish/subscribe  
- Permite transmisión de datos en tiempo real  

#### Implementación en el sistema

- Los nodos sensores actúan como **publicadores (publishers)**, enviando datos  
- El servidor IoT actúa como **broker MQTT**  
- Las aplicaciones o dashboards actúan como **suscriptores (subscribers)**  

Este modelo desacopla los componentes del sistema y facilita la escalabilidad, permitiendo agregar nuevos nodos sin modificar la arquitectura.

---

## 3. Proceso de Validación

### 3.1 Configuración de la Simulación

El sistema fue implementado y validado utilizando Cisco Packet Tracer.

La simulación incluye:

- Dispositivos IoT (nodos sensores)  
- Router inalámbrico (gateway)  
- Servidor IoT  

Todos los dispositivos fueron configurados dentro de la misma red IP para garantizar la conectividad.

---

### 3.2 Configuración de Red

Cada dispositivo fue asignado a una dirección IP dentro de la misma subred.

El router fue configurado como gateway predeterminado, permitiendo la comunicación entre dispositivos.

Se estableció conectividad inalámbrica mediante WiFi, asegurando que todos los nodos estuvieran conectados a la misma red.

---

### 3.3 Pruebas de Conectividad

La conectividad se verificó mediante:

- Conexión exitosa de los dispositivos a la red inalámbrica  
- Transmisión de datos entre nodos sensores y servidor IoT  
- Verificación de la comunicación dentro del entorno IoT  

Todos los dispositivos lograron comunicarse correctamente, validando el diseño propuesto.

---

### 3.4 Problemas y Soluciones

Durante el proceso de validación se presentaron algunos desafíos:

- Problemas iniciales de conectividad debido a configuraciones incorrectas de IP  
- Retrasos en la comunicación entre dispositivos  

Estos problemas se resolvieron mediante:

- Verificación de que todos los dispositivos estuvieran en la misma red  
- Configuración correcta del gateway  
- Ajustes en la configuración de red en Cisco Packet Tracer  

Este proceso permitió mejorar la estabilidad y confiabilidad del sistema.

---

## 4. Trabajo en Equipo

El proyecto se desarrolló de manera colaborativa, asegurando la participación de todos los integrantes:

- **Diseño y arquitectura**: Bruno y Brainer  
- **Simulación y validación**: Bruno  
- **Documentación y presentación**: Bruno  

Se realizaron reuniones periódicas para discutir avances, compartir ideas y resolver problemas técnicos.

---

## 5. Conclusión

El componente de conectividad del sistema IoT de monitoreo de calidad del aire fue diseñado y validado exitosamente.

El uso de una red de sensores inalámbrica junto con el protocolo MQTT permite una comunicación eficiente, escalable y en tiempo real entre los dispositivos.

Este proyecto demuestra cómo las tecnologías IoT pueden aplicarse de manera efectiva para resolver problemáticas ambientales, ofreciendo una solución flexible y adaptable.

---

## 6. Referencias

- MQTT.org – Especificación del protocolo MQTT  
- Documentación de Cisco Packet Tracer  
- Organización Mundial de la Salud (OMS) – Guías de calidad del aire  