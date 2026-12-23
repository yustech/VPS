# Despliegue de una API de incidencias

Elige una sola ruta. Todas utilizan la misma aplicación FastAPI de `alumnos/app`. Descarga el material y abre el HTML en el navegador.

| Proveedor | Práctica | Guion docente |
|---|---|---|
| Oracle Cloud · sujeto a disponibilidad gratuita | [Alumno](alumnos/practica_vps.html) | [Profesor](profesor/guion_profesor_vps.html) |
| AWS Lightsail | [Alumno](alumnos/practica_aws.html) | [Profesor](profesor/guion_profesor_aws.html) |
| IONOS VPS · pago voluntario | [Alumno](alumnos/practica_ionos.html) | [Profesor](profesor/guion_profesor_ionos.html) |

## Distribución

Comparte la carpeta alumnos o entrega [el ZIP de IONOS](practica_ionos_alumnos.zip) a quienes elijan esa ruta. El ZIP es autónomo. No hace falta dar acceso al repositorio privado.

Para IONOS sigue la preparación manual de la guía. Reserva preparar-vps.sh para el entorno original con iptables. El comprobador docente usa el puerto 8000 en las tres rutas. Mantén fuera de Git las listas reales de alumnos, IP y credenciales.
