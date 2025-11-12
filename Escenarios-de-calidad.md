|CODIGO-ESENARIO|FUENTE DEL ESTIMULO|ESTIMULO|ENTORNO|ARTEFACTO AFECTADO|RESPUESTA ESPERADA|CRITERIO DE EVALUACION|
|---------------|-------------------|--------|-------|------------------|------------------|----------------------|
|EC-01 Rendimiento|Solicitud de menú o personalización|Usuario Final|Carga Normal|backend y UI|Respuestas en menos de 2 segundos|Tiempo de respuesta medido en pruebas funcionales|
|EC-02 Disponibilidad|Administrador del sistema|Solicitudes continuas durante operación|24/7|Infraestructura|Disponibilidad ≥ 99.5%|Monitoreo con herramientas como UptimeRobot o Prometheus|
|EC-03 Escalabilidad|Usuario / atacante externo|Acceso a datos sensibles|Red pública|Base de datos y API|Cifrado y protección conforme a estándares como AES y HTTPS|Pruebas de penetración y cumplimiento de OWASP|
|EC-04 Seguridad en transmisión de datos|Usuarios simultáneos|Envío masivo de pedidos|Alta concurrencia|Servidor de pedidos|Manejo de >500 pedidos sin degradación|Pruebas de carga con JMeter o Locust|
|EC-05 Accesibilidad multiplataforma|Usuario móvil o navegador|Acceso desde distintos dispositivos|Multiplataforma|Interfaz y adaptabilidad|Acceso fluido desde Android/iOS y navegadores modernos|Pruebas de compatibilidad en distintos dispositivos|
|EC-06 Interoperabilidad con servicios extremos|Usuario realizando pago|Solicitud de transacción|Integración con pasarelas|Módulo de pagos|Comunicación exitosa con PayU, MercadoPago, etc
|Validación de APIs y pruebas de integración|
|EC-07 Auditoria y trazabilidad|Administrador / auditor|Revisión de actividad del sistema|Post-operación|Sistema de logging|Registro completo de logs para trazabilidad y auditoría|Verificación de logs y análisis de eventos|
|EC-08 Tolerancia a fallos y recuperación|Usuario / sistema interno|Fallo inesperado|Operación normal o crítica|Módulo de recuperación|Recuperación automática o aviso controlado|Pruebas de resiliencia y simulación de fallos|
|EC-09 Usabilidad y experiencia de usuario|Usuario de cualquier perfil|Interacción con la interfaz|Uso cotidiano|Interfaz gráfica|Navegación intuitiva y accesible para todos los perfiles|Pruebas de usabilidad y accesibilidad (ej. WCAG)|
|EC-10 Cumplimiento legar y protección de datos|Entidad reguladora / usuario|Manejo de datos personales|Contexto colombiano|Base de datos y políticas|Cumplimiento de la Ley 1581 de 2012|Auditoría legal y revisión de políticas de privacidad|
