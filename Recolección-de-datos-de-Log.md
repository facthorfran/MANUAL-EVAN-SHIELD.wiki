## 1.1 Recolección de datos de Log


***

La recolección de datos de Log es el proceso en tiempo real para dar sentido a los registros generados por servidores o dispositivos. Este componente puede recibir registros a través de archivos de texto o registros de log de Windows. También puede recibir registros de log directamente a través de syslog remoto, lo que es útil para firewalls y otros dispositivos similares.

El propósito de este proceso es la identificación de errores del sistema o de la aplicación, configuraciones incorrectas, intentos de intrusión, violaciones de políticas o problemas de seguridad.

Los requisitos de memoria y CPU del agente Evan Shield son insignificantes, ya que su función principal es enviar eventos al administrador. Sin embargo, en el administrador de Evan Shield, el consumo de CPU y la memoria pueden aumentar rápidamente dependiendo de los eventos por segundo (EPS) que el administrador tiene que analizar.

## Contenido

### 1.1.1 Cómo funciona

* 1.1.1.1 Recolección de registros de log
* 1.1.1.2 Análisis
* 1.1.1.3 Alerta

### 1.1.2 Cómo recopilar registros log de Windows

* 1.1.2.1 Registro de eventos de Windows frente a canal de eventos de Windows
* 1.1.2.2 Supervisar registro de eventos de Windows con Evan Shield
* 1.1.2.3 Supervisar el canal de eventos de Windows con Evan Shield

### 1.1.3 Configuración

* 1.1.3.1 Uso básico
* 1.1.3.2 Monitoreo de registros usando patrones comodín para nombres de archivos
* 1.1.3.3 Monitoreo de registros basados en fechas
* 1.1.3.4 Usando variables de entorno
* 1.1.3.5 Usando múltiples salidas

### 1.1.4 Preguntas más frecuentes

* 1.1.4.1 ¿Se analizan los registros de log de cada agente?
* 1.1.4.2 ¿Con qué frecuencia monitorea el administrador los registros log?
* 1.1.4.3 ¿Cuánto tiempo se almacenan los registros log en el servidor?
* 1.1.4.4 ¿Cómo me ayuda esto con el cumplimiento normativo?
* 1.1.4.5 ¿Cómo es el uso de la CPU en los agentes?
* 1.1.4.6 ¿De dónde Evan Shield obtiene los mensajes de registro log?
* 1.1.4.7 ¿puede firewall, VPN, enviar registros log de autenticación a Evan Shield?
* 1.1.4.8 ¿Qué información debería extraer Evan Shield de mis registros de logs?
* 1.1.1.9 ¿Puedo ignorar eventos que no son importantes?

