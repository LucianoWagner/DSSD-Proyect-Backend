# ProjectPlanning Backend Proxy API 🚀

Este repositorio contiene la **API de Orquestación** para el sistema de Planificación de Proyectos. Desarrollada con **FastAPI**, esta pieza actúa como el núcleo inteligente (proxy) que conecta el frontend con los servicios de persistencia y el motor de procesos de negocio.

## 📌 Visión General

El objetivo principal de este proyecto es actuar como un **Proxy Apátrida (Stateless)** que orquestador flujos complejos de trabajo. No almacena datos localmente; su responsabilidad es validar, transformar y coordinar solicitudes entre:

1.  **Next.js Frontend**: La interfaz de usuario única con la que interactúa.
2.  **Cloud Persistence API**: Encargada de la base de datos (PostgreSQL) y la autenticación JWT.
3.  **Bonita BPM**: El motor de procesos que gestiona el workflow de los proyectos.

## 🛠️ Stack Tecnológico

-   **Framework:** FastAPI (Python 3.12+)
-   **Gestor de Paquetes:** `uv` (extremadamente rápido)
-   **Clientes Async:** `httpx` para comunicación con microservicios.
-   **Validación:** Pydantic v2.
-   **Despliegue:** Docker & Docker Compose.

## 🏗️ Arquitectura de Orquestación

Una de las características clave es la gestión de flujos atómicos. Por ejemplo, al crear un proyecto:
1.  Se valida la entrada.
2.  Se persiste en la **Cloud API**.
3.  Se inicia un caso en **Bonita BPM**.
4.  **Rollback Automático**: Si Bonita falla, el sistema elimina automáticamente el registro en la Cloud API para mantener la consistencia.

## 📂 Documentación Detallada

Para profundizar en aspectos específicos del proyecto, consulta los siguientes archivos:

-   📖 **[Guía de Inicio Rápido](QUICK_START.md)**: Cómo levantar el entorno y probar los flujos con datos reales de Bonita.
-   🤖 **[Documentación de Agentes](AGENTS.md)**: Reglas de diseño, arquitectura y estándares de codificación.
-   🔌 **[Proxy API Docs](PROXY_API_DOCUMENTATION.md)**: Detalle de los endpoints y contratos de la API.
-   🧠 **[Claude API Docs](CLAUDE_API_DOCUMENTATION.md)**: Documentación técnica extendida para desarrolladores.
-   🧪 **[Testing de Bonita](README_BONITA_TESTING.md)**: Guía sobre cómo se integran y testean los procesos de BPM.

---
*Este proyecto fue desarrollado como parte de un trabajo grupal para la materia DSSD.*
