# Configuración

## Archivos principales

- `.env`
- `application.properties`
- `application.yml` (opcional)
- `docker-compose.yml` (opcional)

## Ejemplo de configuración

```properties
server.port=8080
spring.datasource.url=jdbc:mysql://localhost:3306/museo_db
spring.datasource.username=root
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
```

## Requisitos previos

- Base de datos creada (museo_db)
- Variables de entorno definidas
- Credenciales válidas
- Puerto 8080 disponible

[⬅ Volver al inicio](Home)