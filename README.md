# Sistema de Monitoreo Ambiental (Placa Madre Rev. D)

**Autor:** Alejandro Rebolledo (arebolledo@udd.cl | edo@udd.cl)
**Versión:** 0.4 Sensores Externos (V0_0_4)

## Descripción General
Este firmware implementa un sistema integrado para monitorear múltiples parámetros ambientales y climáticos, basado en un ESP32. El sistema se encarga de adquirir datos desde diversos sensores:
- Sensores Analógicos externos e I2C (TVOC, SO2, NO2, CO, OX, NO).
- Sensores vía UART (PMS5003 PLAN TOWER, MH-Z19).
- Sensores RS485 / Modbus (Estación Meteorológica, Radiación UV).
- Interfaz Serie para captura de fotos con cámara externa.

Los datos recolectados se almacenan de manera robusta en una tarjeta SD en formato CSV, junto con mediciones del estado del sistema (batería, señal celular). Posteriormente, toda la información (y fotografías) se transmite a un servidor mediante un módem GSM/LTE (SIM7600) vía HTTP POST.

## Características Principales
- Adquisición de datos concurrente y redundante (SD + Transmisión).
- Integración con módem SIM7600 para conectividad MQTT/HTTP en terreno.
- Watchdog Timer (WDT) para autorecuperación de fallos de comunicación.
- Almacenamiento local mediante interfaz SPI a tarjeta SD.
- Máquina de estados para reintento de envío en caso de fallas de la red eléctrica o celular.


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (CC BY-NC 4.0) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
