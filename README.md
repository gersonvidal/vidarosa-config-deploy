# Configuración de despliegue

Repositorio dedicado a la configuración de despliegue del proyecto utilizando **Docker Compose** y **Nginx**.

## Ramas

* `prod-testing`: contiene la configuración que iría en el servidor o VPS.
* `testing`: contiene la configuración para probar localmente, simulando el entorno del VPS.

## Tecnologías

* Docker
* Docker Compose
* Nginx

## Uso básico

Levantar servicios:

```bash
docker compose up -d
```

Detener servicios:

```bash
docker compose down
```

## Nota

Antes de ejecutar la configuración, se deben definir correctamente las variables de entorno requeridas.
