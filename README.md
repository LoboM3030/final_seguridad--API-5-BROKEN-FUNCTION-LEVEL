# ⚠️ Banco Ficticio — Escenario Propenso a Broken Function Level Authorization (API5 / BFLA)

Aplicación web desarrollada en **Python** con **Flask** que simula un entorno bancario **intencionalmente vulnerable** a **OWASP API5: Broken Function Level Authorization (BFLA)**. Este proyecto sirve como caso de estudio y línea base para analizar fallas en el control de acceso a nivel de función antes de aplicar medidas de seguridad.

> **Aviso educativo:** Este repositorio está diseñado únicamente con fines académicos y de demostración de seguridad. No debe utilizarse en entornos productivos.

---

## 🎯 Objetivo del proyecto
Demostrar cómo una aplicación que organiza sus rutas por roles puede quedar expuesta a escalada vertical de privilegios cuando no verifica adecuadamente los permisos del usuario en el servidor antes de ejecutar acciones sensibles o administrativas.

## 🧱 Estructura y módulos
* **Autenticación (`/auth`):** gestión básica de inicio de sesión y acceso.
* **Módulos por rol (`/administrador`, `/empleado`, `/cliente`):** blueprints separados que definen endpoints específicos según el perfil de usuario.
* **Base de datos (`init_db()`):** inicialización automática al arrancar la aplicación con manejo de excepciones.
* **Logging (`app.log`):** registro de actividad, eventos de arranque y errores con marca de tiempo y nivel de severidad.
* **Vista principal (`/`):** renderizado de `index.html` mediante las plantillas y archivos estáticos de Flask.

---

## 🛠️ Tecnologías utilizadas
* **Lenguaje:** Python
* **Framework web:** Flask (Blueprints, Jinja2)
* **Registro de eventos:** Módulo `logging` de Python (`app.log`)

---
