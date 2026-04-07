# Arquitectura

## Componentes principales

- **Frontend:** HTML, CSS (interfaz web)
- **Backend:** Java con Spring Boot (arquitectura MVC)
- **Base de datos:** MySQL
- **Infraestructura:** Aplicación local con servidor embebido (Spring Boot)

## Diagrama

```mermaid
flowchart LR
    U[Empleado del museo] --> W[Interfaz Web]
    W --> C[Controladores Spring MVC]
    C --> S[Servicios]
    S --> R[Repositorio]
    R --> D[(Base de Datos MySQL)]
```

## Consideraciones

### Separación de responsabilidades
El sistema sigue el modelo MVC, lo que permite dividir la lógica en:
- Vista (interfaz)
- Controlador (gestión de peticiones)
- Modelo (datos)

### Escalabilidad
El sistema puede crecer agregando nuevas funcionalidades sin afectar las existentes.

### Seguridad
Se pueden implementar mecanismos de autenticación y control de acceso para proteger la información.

### Mantenibilidad
El uso de Spring Boot y una arquitectura por capas facilita la actualización y mantenimiento del sistema.