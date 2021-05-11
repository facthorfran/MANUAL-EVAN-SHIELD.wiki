## Recolección de datos de Log


***

La recolección de datos de Log es el proceso en tiempo real para dar sentido a los registros generados por servidores o dispositivos. Este componente puede recibir registros a través de archivos de texto o registros de log de Windows. También puede recibir registros de log directamente a través de syslog remoto, lo que es útil para firewalls y otros dispositivos similares.

El propósito de este proceso es la identificación de errores del sistema o de la aplicación, configuraciones incorrectas, intentos de intrusión, violaciones de políticas o problemas de seguridad.

Los requisitos de memoria y CPU del agente Evan Shield son insignificantes, ya que su función principal es enviar eventos al administrador. Sin embargo, en el administrador de Evan Shield, el consumo de CPU y la memoria pueden aumentar rápidamente dependiendo de los eventos por segundo (EPS) que el administrador tiene que analizar.

## Contenido

### 1. Cómo funciona

* 1.1 Recolección de registros de log
* 1.2 Análisis
* 1.3 Alerta

### 2. Cómo recopilar registros log de Windows

* 2.1 Registro de eventos de Windows frente a canal de eventos de Windows
* 2.2 Supervisar registro de eventos de Windows con Evan Shield
* 2.3 Supervisar el canal de eventos de Windows con Evan Shield



