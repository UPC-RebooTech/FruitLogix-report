# Conclusiones

- La delimitación de la solución mediante Domain-Driven Design (DDD) permitió traducir con exactitud la complejidad de la cadena de suministro agroindustrial a un ecosistema de software modular, donde cada contexto delimitado resuelve responsabilidades operativas bien definidas sin interferir en los procesos de otros módulos.
- La adopción de una arquitectura en capas fundamentada en Clean Architecture e inversión de dependencias garantiza que la lógica de negocio central permanezca completamente aislada de la infraestructura, los marcos de trabajo y las bases de datos, facilitando futuras evoluciones tecnológicas, mantenimiento continuo y pruebas automatizadas.
- La articulación entre el modelo de componentes C4 y los canales de interacción orientados a la aplicación móvil valida la viabilidad de la plataforma para operar en entornos operativos reales, ofreciendo una estructura escalable capaz de soportar un incremento gradual en el volumen de lotes, auditorías y usuarios concurrentes.
- La falta de visibilidad operativa y las mermas críticas durante el traslado en frío identificadas en la formulación del problema se abordaron mediante la integración del bounded context de Infrastructure & IoT y el monitoreo logístico en la aplicación móvil. El acceso en tiempo real a alertas telemáticas y al estado de los sensores permitió mitigar la asimetría informativa entre los transportistas y los centros de acopio.
- Se comprobó que el supuesto inicial sobre la disposición de los distribuidores para utilizar interfaces operativas complejas en ruta requería un ajuste sustancial hacia flujos de interacción directos y de baja fricción. Los usuarios priorizan la visualización visual de severidades (alertas críticas y advertencias) y el reconocimiento inmediato de estados por encima de tablas analíticas densas durante el tránsito de la carga. 
- La hipótesis de que centralizar las métricas de telemetría y geolocalización reduciría la incertidumbre en la cadena de frío resultó validada en las pruebas funcionales. Los criterios de éxito orientados a la velocidad de respuesta ante anomalías térmicas y a la interpretabilidad de incidencias se alcanzaron satisfactoriamente mediante el uso de componentes declarativos de Jetpack Compose y la estandarización de códigos de severidad visual.

# Video App Validation

En este enlace se encuentra nuestro video de validación de las aplicaciones:

[https://youtu.be/xjDSO3xecXI?si=JDac8LS4jvVbkj5K](https://youtu.be/xjDSO3xecXI?si=JDac8LS4jvVbkj5K)

# Video About-The-Product

En este enlace se encuentra nuestro video About The Product:

![AboutTheProduct](../assets/collabs/AboutTheProduct.png)

[https://youtu.be/uZD-SRziECo?si=6gu7HuJ1pCZOAMQ7](https://youtu.be/uZD-SRziECo?si=6gu7HuJ1pCZOAMQ7)

# Video About-The-Team

En este enlace se encuentra nuestro video About The Team:

![AboutTheTeam](../assets/collabs/AboutTheTeam.png)

[https://youtu.be/XtcDPxM79rw?si=_oqFsJ--F-o3d0NZ](https://youtu.be/XtcDPxM79rw?si=_oqFsJ--F-o3d0NZ)