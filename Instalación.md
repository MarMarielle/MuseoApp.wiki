# Instalación

## Clonar repositorio

```bash
git clone https://github.com/MarMarielle/MuseoApp.git
cd MuseoApp
```

## Instalar dependencias

### Backend
```bash
mvn clean install
```

### Frontend
```bash
# No aplica (incluido en el backend con Spring Boot)
```

## Configurar variables de entorno

```env
APP_PORT=8080
DB_HOST=localhost
DB_PORT=3306
DB_NAME=museo_db
DB_USER=root
DB_PASSWORD=password
```

## Ejecutar en desarrollo

### Backend
```bash
mvn spring-boot:run
```

### Frontend
```bash
# No aplica
```

## Pruebas manuales

- Levantar la aplicación
- Acceder desde el navegador en: http://localhost:8080
- Validar operaciones básicas:
  - Crear registros
  - Editar registros
  - Eliminar registros
  - Consultar información
- Revisar logs en consola

[⬅ Volver al inicio](Home)