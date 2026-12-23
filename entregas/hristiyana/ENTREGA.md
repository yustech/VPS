# Entrega: despliegue de la API en AWS Lightsail

**Alumna:** Hristiyana Petkova
**Fecha:** 23/12/2026
**Proveedor:** AWS Lightsail (guía `alumnos/practica_aws.html`)

## Dirección de la API

- API: <http://3.71.19.208:8000>
- Documentación: <http://3.71.19.208:8000/docs>

## Servidor

| Dato | Valor |
|---|---|
| Instancia | `curso-vps` |
| Región | Frankfurt, zona A (`eu-central-1a`) |
| Sistema | Ubuntu 24.04 LTS (OS Only) |
| Plan | 1 GB RAM, 2 vCPU, 40 GB SSD |
| Red | Dual-stack, IPv4 pública `3.71.19.208` |
| Acceso | Solo con clave SSH (`aws_curso`, RSA 4096, con frase de paso) |
| Swap | 2 GB (`/swapfile`) |

## Cortafuegos

- Lightsail, IPv4: TCP 22 (SSH) y TCP 8000 (API, abierto durante la demostración).
- Lightsail, IPv6: el 8000 no está abierto.
- `ufw` en Ubuntu: inactivo.

## `uname -m`

```
x86_64
```

## `systemctl status curso-api --no-pager`

```
● curso-api.service - API de incidencias del curso (FastAPI + Uvicorn)
     Loaded: loaded (/etc/systemd/system/curso-api.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-12-23 10:20:25 UTC; 4min 13s ago
   Main PID: 5822 (uvicorn)
      Tasks: 2 (limit: 639)
     Memory: 42.2M (peak: 42.7M)
        CPU: 1.063s
     CGroup: /system.slice/curso-api.service
             └─5822 /home/ubuntu/app/.venv/bin/python3 /home/ubuntu/app/.venv/bi…
```

El servicio usa el fichero [`curso-api.service`](curso-api.service) con mi nombre en `AUTOR_PRACTICA`. Sigue respondiendo con VS Code cerrado:

```
GET http://3.71.19.208:8000/
{"mensaje":"Hola desde el servidor de Hristiyana Petkova","docs":"/docs"}
```

## Pruebas

- `pytest -q` en el servidor: **5 passed**.
- Desde el PC por la IP pública: `GET /salud` → 200 y `POST /incidencias` → 201.
- Desde el móvil con datos móviles (5G): `/docs` abre, y dos `POST /incidencias` (prioridades 1 y 2) devuelven **201**.

Incidencias en el servidor al hacer la entrega (`GET /incidencias` → 200):

| id | título | prioridad |
|---|---|---|
| 1 | string | 1 |
| 2 | Impresora de recepción sin tóner | 1 |
| 3 | Wifi lenta en la sala 2 | 2 |

## Capturas desde el móvil

1. [`/docs` abierta en el móvil](capturas/01_docs_movil.jpg)
2. [`GET /incidencias`, petición](capturas/02_get_incidencias.png)
3. [`GET /incidencias`, respuesta con las incidencias de prioridad 1 y 2](capturas/03_get_incidencias_respuesta.png)

## Eliminación de recursos

Pendiente: cuando el profesor valide la entrega, se quita la regla del puerto 8000, se borra la instancia `curso-vps` y se revisa Billing (paso 11).
