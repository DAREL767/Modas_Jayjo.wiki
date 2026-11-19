## Arquitectura del Sistema — Modas Jayjo

La aplicación **Modas Jayjo** implementa una arquitectura cliente-servidor desacoplada en la nube, compuesta por un frontend web moderno, un backend asíncrono para operaciones de punto de venta (POS) y gestión, una capa de persistencia en la nube y un flujo de integración y despliegue continuo (CI/CD).


<img width="1500" height="800" alt="MODas Jayjo" src="https://github.com/user-attachments/assets/3191d543-9b6b-41b4-b966-bdbaf1957ca0" />

---

### Componentes Principales

* **Cliente (Browser / Móvil POS):** Interfaz utilizada desde navegador web o dispositivo móvil para operar el punto de venta y consultar el catálogo. Se comunica de forma segura con el frontend mediante **HTTPS / JWT**.
* **Frontend & CDN (Vercel):** Aplicación web construida con **React** y **Vite**, distribuida a través de la red Edge CDN de **Vercel**. Gestiona el inicio de sesión mediante **Google OAuth 2.0** (intercambio bidireccional de autenticación y tokens) y consume los servicios del backend.
* **Backend API (FastAPI / Render):** API desarrollada en **Python 3.12 con FastAPI** (enfoque asíncrono) y alojada en **Render**. Centraliza los **Servicios Core** del negocio:
  * **Ventas POS**
  * **Inventario**
  * **Cierres**
  * **Usuarios**
* **Base de Datos Principal:** Agrupa el almacenamiento de **MongoDB Atlas** (base de datos NoSQL en la nube) y la gestión de **Media / Imágenes** asociada al catálogo de prendas y comprobantes. El backend realiza operaciones de lectura y escritura de forma bidireccional sobre esta capa.
* **Automatización y Despliegue (GitHub + CI/CD):** Pipeline apoyado en **GitHub** y un **Self-Hosted Runner** encargado de ejecutar pruebas automatizadas (incluyendo pruebas de integración y validación sobre entornos de prueba en Atlas) y disparar despliegues continuos hacia **Vercel** y **Render**.

---

### Flujo General del Sistema

1. **Acceso y seguridad:** El usuario ingresa desde el **Cliente** al **Frontend** alojado en **Vercel** mediante **HTTPS / JWT**.
2. **Autenticación:** Cuando corresponde, el **Frontend** coordina el inicio de sesión seguro con **Google OAuth 2.0**.
3. **Peticiones de negocio:** Las operaciones del POS y administración (ventas, inventario, cierres, usuarios y consulta/carga de recursos) se envían hacia el **Backend API (FastAPI)** en **Render**.
4. **Persistencia de datos:** El **Backend** procesa la lógica de forma asíncrona y lee/escribe información de manera bidireccional en la **Base de Datos Principal** (**MongoDB Atlas** y recursos multimedia).
5. **Integración y despliegue continuo:** En paralelo, el flujo de **GitHub + CI/CD** con **Self-Hosted Runner** valida los cambios mediante pruebas automatizadas y actualiza los entornos desplegados ante nuevos commits o pull requests.

---

### Resumen del Stack Tecnológico

| Capa | Tecnología / Servicio | Alojamiento / Infraestructura |
| :--- | :--- | :--- |
| **Frontend** | React + Vite | Vercel (Edge CDN) |
| **Autenticación** | Google OAuth 2.0 / JWT | Google Cloud / HTTPS |
| **Backend** | Python 3.12 + FastAPI (Async) | Render |
| **Base de Datos** | MongoDB Atlas (NoSQL) + Media | MongoDB Cloud |
| **CI/CD y Pruebas** | GitHub Actions | Self-Hosted Runner |

