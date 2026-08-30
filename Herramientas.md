# 4. Herramientas y Justificación del Stack Tecnológico

A continuación se describen y justifican las herramientas, lenguajes de programación y servicios elegidos para la arquitectura del proyecto, cumpliendo con las restricciones del curso.

---

### 1. Lenguaje y Backend
* **Python (con FastAPI):** 
  * **Por qué se eligió:** Python permite una alta velocidad de desarrollo y legibilidad de código. Se utiliza **FastAPI** por ser un framework ligero orientado a objetos, con excelente rendimiento asíncrono y la capacidad de generar documentación automática interactiva de los endpoints (Swagger UI).

### 2. Base de Datos
* **MongoDB (NoSQL) + MongoDB Atlas:**
  * **Por qué se eligió:** Las prendas de ropa poseen múltiples atributos variables (tallas, colores, tipos de tela, códigos de barra). Un modelo de documentos JSON en MongoDB ofrece la flexibilidad necesaria sin requerir migraciones complejas de esquemas SQL. La capa gratuita de **MongoDB Atlas** garantiza almacenamiento persistente y seguro en la nube accesible desde cualquier lugar.

### 3. Frontend e Interfaz de Usuario
* **React + Vite (con TailwindCSS):**
  * **Por qué se eligió:** Permite construir una interfaz web modular, reactiva y rápida. Se integra **TailwindCSS** para un diseño responsivo adaptado a dispositivos móviles sin sobrecarga de código CSS tradicional.
* **Librería `html5-qrcode`:**
  * **Por qué se eligió:** Librería JavaScript ligera que permite acceder a la cámara del teléfono móvil directamente desde el navegador web para decodificar códigos de barras y QR sin necesidad de instalar una app nativa.

### 4. Autenticación y Control de Acceso
* **Google OAuth 2.0:**
  * **Por qué se eligió:** Cumple directamente con el requisito de integrar un método de autenticación externo estándar. Proporciona una experiencia de inicio de sesión rápida y segura tanto para los administradores como para los empleados.

### 5. Control de Versiones y Despliegue
* **Git + GitHub:** Control de versiones distribuido para la colaboración del equipo y gestión de la documentación mediante la Wiki oficial.
* **Vercel / Render:** Plataformas de hosting en la nube con nivel gratuito para el despliegue automático del frontend y backend en entornos HTTPS seguros.