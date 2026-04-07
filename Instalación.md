# Instalación

## Clonar repositorio

```bash
git clone https://github.com/MarMarielle/MuseoApp.git
cd MuseoApp
```

## Generar archivo WAR

```bash
mvn clean package
```

El archivo generado se encontrará en la carpeta:

```
target/MuseoApp.war
```

## Desplegar en Tomcat

1. Copiar el archivo `.war` en la carpeta:
```
apache-tomcat-9/webapps/
```

2. Iniciar el servidor Tomcat

3. Acceder desde el navegador:
```
http://localhost:8080/MuseoApp
```

## Pruebas manuales

- Levantar el servidor Tomcat
- Acceder desde el navegador
- Validar:
  - Registro de visitas
  - Edición de registros
  - Eliminación de registros
  - Consulta de información

[⬅ Volver al inicio](Home)