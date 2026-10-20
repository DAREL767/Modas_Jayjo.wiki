# 6. Gestión de Riesgos de Software
 
Este documento identifica, evalúa y da seguimiento a los riesgos del proyecto **Modas Jayjo POS**. Se basa en el estado real del repositorio (rama `develop`), los requerimientos no funcionales y el acta de validación con el cliente. Se revisa al cierre de cada avance.
 
---
 
## 1. Escala de valoración
 
| Nivel | Probabilidad | Impacto |
| :--- | :--- | :--- |
| **Baja** (1) | Poco probable que ocurra | Afecta una función secundaria; se corrige sin retrasar la entrega |
| **Media** (2) | Puede ocurrir | Retrasa una funcionalidad o exige retrabajo |
| **Alta** (3) | Probable que ocurra | Compromete una funcionalidad clave, los datos o la entrega |
 
**Severidad = Probabilidad × Impacto.** 1–2: bajo · 3–4: medio · 6–9: alto.
 
**Estados:** `Activo` (vigilado), `Mitigado` (ya hay controles aplicados), `Materializado` (ya ocurrió y se resolvió).
 
---
 
## 2. Registro de riesgos
 
| ID | Riesgo | Categoría | Prob. | Imp. | Severidad | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| R-01 | Dependencia de un único desarrollador | Proyecto | 3 | 3 | **9 (Alto)** | Activo |
| R-02 | Frontend rezagado respecto al backend y funciones pendientes (escáner por cámara, balances) | Alcance / Cronograma | 3 | 3 | **9 (Alto)** | Activo |
| R-03 | Despliegue tardío en la nube (HTTPS, CORS, variables de entorno) | Despliegue | 2 | 3 | **6 (Alto)** | Activo |
| R-04 | Filtración de secretos y credenciales | Seguridad | 2 | 3 | **6 (Alto)** | Mitigado |
| R-05 | Acceso no autorizado por mala configuración de Google OAuth o de roles | Seguridad | 2 | 3 | **6 (Alto)** | Mitigado |
| R-06 | Inconsistencias en ventas y cierre de caja (cobros duplicados, descuadres) | Datos / Negocio | 2 | 3 | **6 (Alto)** | Mitigado |
| R-07 | Escaneo por cámara lento o no compatible en teléfonos del cliente | Rendimiento / Usabilidad | 2 | 2 | **4 (Medio)** | Activo |
| R-08 | Índices únicos de MongoDB bloquean el arranque con datos duplicados | Datos | 2 | 2 | **4 (Medio)** | Mitigado |
| R-09 | Pruebas de integración dependen de un runner autoalojado | Calidad / Infraestructura | 2 | 2 | **4 (Medio)** | Activo |
| R-10 | Límites o indisponibilidad de MongoDB Atlas (capa gratuita) | Infraestructura | 1 | 3 | **3 (Medio)** | Activo |
| R-11 | Incompatibilidad entre dependencias | Técnico | 2 | 1 | **2 (Bajo)** | Materializado |
| R-12 | Cambios de alcance o poca disponibilidad del cliente para validar | Requerimientos | 2 | 2 | **4 (Medio)** | Activo |
 
---
 
## 3. Detalle y plan de respuesta
 
### R-01 — Dependencia de un único desarrollador
* **Descripción:** Un solo integrante cubre backend, frontend, QA y documentación. Una enfermedad, un bloqueo técnico o la carga académica detienen todo el proyecto.
* **Mitigación:** Flujo de ramas y Pull Requests documentado en `SCM.md`; documentación al día en la wiki; priorización MoSCoW para proteger los *Must have*.
* **Contingencia:** Recortar los *Should/Could have* y entregar un MVP reducido pero funcional.
### R-02 — Frontend rezagado y funciones pendientes
* **Descripción:** El backend cubre autenticación, usuarios, inventario, ventas y caja, pero el frontend aún está en construcción. El escáner por cámara (HU-03, RNF-02), la compresión de imágenes (RNF-04) y los balances (HU-07) no están implementados.
* **Mitigación:** Construir el frontend por historias de usuario, empezando por el flujo de venta y cierre de caja (el de mayor valor para el cliente), sobre el cliente de API ya existente.
* **Contingencia:** Dejar la captura manual de códigos como alternativa si el escáner no llega a tiempo.
### R-03 — Despliegue tardío
* **Descripción:** Hasta ahora solo existe integración continua; no hay despliegue. Errores de CORS, HTTPS o variables de entorno suelen aparecer únicamente en producción.
* **Mitigación:** Desplegar de forma temprana en Vercel/Render, configurar `CORS_ORIGINS` solo con el origen HTTPS real y usar variables de entorno (hay `.env.example` en backend y frontend).
* **Contingencia:** Entorno de demostración local documentado en los README.
### R-04 — Filtración de secretos y credenciales
* **Descripción:** `MONGODB_URI`, `SECRET_KEY` y las credenciales del administrador inicial, si se publican en el repositorio, comprometen toda la información.
* **Controles aplicados:** `.env` ignorado en `.gitignore`, solo se versionan los `.env.example` y `SCM.md` prohíbe subir secretos.
* **Acción residual:** Rotar las credenciales si alguna vez se expusieron y activar el escaneo de secretos de GitHub.
### R-05 — Acceso no autorizado
* **Descripción:** Una mala configuración de `GOOGLE_CLIENT_IDS` o de los roles podría permitir el ingreso a cuentas no autorizadas (RNF-05, RNF-06).
* **Controles aplicados:** Validación de la audiencia del token de Google, lista de usuarios autorizados, protección de rutas en el backend y pruebas automatizadas de autenticación (CR-017, CR-014).
* **Acción residual:** Revisión cuidadosa de cada cambio en autenticación y autorización, como exige `SCM.md`.
### R-06 — Inconsistencias en ventas y cierre de caja
* **Descripción:** Un reintento de red podría registrar la misma venta dos veces, o el cierre de caja podría no cuadrar con el efectivo físico.
* **Controles aplicados:** Clave de idempotencia en ventas, operaciones transaccionales sobre MongoDB y cálculo automático de discrepancias en el arqueo (CR-019).
* **Acción residual:** Ampliar las pruebas de los casos límite de caja y validar el flujo con la propietaria.
### R-07 — Escaneo por cámara lento o incompatible
* **Descripción:** El requerimiento exige decodificar en menos de 1,5 s (RNF-02). Algunos teléfonos o navegadores pueden rendir peor, y la cámara solo funciona bajo HTTPS.
* **Mitigación:** Probar en los dispositivos reales del almacén y mantener el ingreso manual del código como respaldo.
### R-08 — Índices únicos con datos duplicados
* **Descripción:** Al iniciar, la aplicación crea índices únicos para usuario y correo. Si la colección ya tiene duplicados, el arranque se detiene.
* **Mitigación:** Detectar y resolver duplicados antes de desplegar una versión nueva (ya documentado en `backend/tests/README.md`).
### R-09 — Runner autoalojado para pruebas de integración
* **Descripción:** Las pruebas contra Atlas se ejecutan en un runner dedicado. Si ese equipo está apagado o sin red, esas pruebas no corren.
* **Mitigación:** Las pruebas unitarias corren en los runners de GitHub; las de integración se ejecutan antes de cada integración a `develop` y quedan registradas en el Pull Request.
### R-10 — Límites o indisponibilidad de MongoDB Atlas
* **Descripción:** La capa gratuita tiene límites de almacenamiento y conexiones, y una caída afecta la operación del almacén (RNF-08).
* **Mitigación:** Monitorear el uso, programar respaldos y documentar la restauración. Si el volumen crece, evaluar un plan de pago.
### R-11 — Incompatibilidad entre dependencias *(materializado)*
* **Descripción:** Se presentaron conflictos entre `bcrypt` y `passlib`, y entre `pymongo` y `motor`.
* **Resolución:** Versiones fijadas en `requirements.txt`, migración a PyMongo Async y validación automática en cada Pull Request.
### R-12 — Cambios de alcance y disponibilidad del cliente
* **Descripción:** El alcance fue aprobado en el Acta N° 01, pero quedan pendientes la validación visual de los mock-ups y las pruebas del MVP con la propietaria.
* **Mitigación:** Registrar cada nuevo requerimiento como solicitud de cambio (CR) con su rama y Pull Request, y agendar con anticipación las sesiones de validación.
---
 
## 4. Seguimiento
 
Los riesgos se revisan al cierre de cada avance. Los de severidad **alta** se atienden primero: R-01 y R-02 condicionan el cronograma, y R-03 es la siguiente acción técnica recomendada, junto con la integración de los flujos alineados a los mock-ups (CR-023).

**Actualización (20 de octubre de 2026):** los flujos de venta, inventario y caja alineados a los mock-ups (CR-023) ya están integrados en `develop` (Pull Request #24). Siguen pendientes el escáner por cámara, la compresión de imágenes, los balances y el despliegue en la nube, por lo que R-02, R-03 y R-07 se mantienen activos.