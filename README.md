# Taller Práctico Jenkins CI/CD con Python

Este proyecto contiene el material base para realizar un taller de 3 horas desde la instalación de Jenkins hasta el despliegue de una aplicación “Hola Mundo” en Python.

## Archivos incluidos
- `app.py` → Aplicación base.
- `test_app.py` → Prueba unitaria con pytest.
- `requirements.txt` → Dependencias.
- `Dockerfile` → Imagen base para despliegue.
- `Jenkinsfile` → Pipeline para CI (instalación + pruebas).
- `Jenkinsfile.docker` → Pipeline extendido para build y despliegue Docker.

## Ejecución local
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pytest
python app.py
```

## Ejemplo de salida
```
Hola Mundo desde Jenkins!
```

## Objetivos del taller
1. Instalar Jenkins con Docker.
2. Crear un pipeline con pruebas automáticas.
3. Construir y desplegar la aplicación como contenedor.
