# 3. Requerimientos No Funcionales

A continuación se listan los Requerimientos No Funcionales (RNF) clasificados por sus atributos de calidad y priorizados según la metodología MoSCoW (Must have, Should have, Could have).

---

### 1. Usabilidad y Experiencia de Usuario (Atributo: Usabilidad)
* **RNF-01 [Alta - Must Have]: Interfaz Responsiva Móvil/Desktop:** La interfaz web debe adaptarse fluidamente a pantallas de teléfonos móviles para facilitar el uso de la cámara al escanear prendas.
* **RNF-02 [Alta - Must Have]: Agilidad en la Captura:** La cámara del dispositivo debe decodificar el código de barras/QR en menos de 1.5 segundos para no pausar el flujo de venta.

---

### 2. Rendimiento y Eficiencia (Atributo: Rendimiento)
* **RNF-03 [Alta - Must Have]: Tiempo de Respuesta:** Las búsquedas de productos en la base de datos de MongoDB mediante el código de barras deben responder en menos de 1 segundo.
* **RNF-04 [Media - Should Have]: Optimización de Imágenes:** Las fotos subidas de los productos deben ser comprimidas automáticamente en el cliente antes de guardarse para no penalizar el tiempo de carga.

---

### 3. Seguridad y Acceso (Atributo: Seguridad)
* **RNF-05 [Alta - Must Have]: Autenticación Centralizada:** El control de acceso debe delegarse a Google OAuth 2.0, garantizando que solo correos electrónicos previamente autorizados puedan ingresar al sistema.
* **RNF-06 [Alta - Must Have]: Protección de Rutas:** El API del backend en Python debe validar la sesión activa en cada petición que consulte o modifique datos contables o de inventario.

---

### 4. Despliegue y Mantenibilidad (Atributo: Disponibilidad)
* **RNF-07 [Alta - Must Have]: Despliegue en la Nube:** La aplicación web y el backend deben estar alojados en un entorno accesible públicamente mediante HTTPS (por ejemplo, Vercel/Render).
* **RNF-08 [Media - Should Have]: Base de Datos en la Nube:** Uso de una instancia administrada de MongoDB Atlas para garantizar la persistencia continua de los datos.