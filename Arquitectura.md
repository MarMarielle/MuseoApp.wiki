# Arquitectura

## Componentes principales

- **Frontend:** HTML, CSS, JSP
- **Backend:** Java (Servlets / JSP)
- **Servidor de aplicaciones:** Apache Tomcat 9
- **Base de datos:** MySQL
- **Infraestructura:** Aplicación desplegada en servidor local (Tomcat)

## Diagrama

```mermaid
flowchart LR
    U[Empleado del museo] --> W[Interfaz Web (JSP/HTML)]
    W --> C[Servlets / Controladores]
    C --> S[Lógica de negocio]
    S --> D[(Base de Datos MySQL)]
```

## Consideraciones

### Separación de responsabilidades
Se divide en capas:
- Vista (JSP / HTML)
- Controlador (Servlets)
- Lógica (clases Java)
- Datos (MySQL)

### Escalabilidad
Puede ampliarse agregando nuevas funcionalidades sin afectar la base del sistema.

### Seguridad
Se pueden implementar validaciones y control de acceso a nivel de aplicación.

### Mantenibilidad
La estructura por capas facilita modificaciones y mantenimiento.

[⬅ Volver al inicio](Home)