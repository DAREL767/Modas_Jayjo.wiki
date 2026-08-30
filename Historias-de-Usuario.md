# 2. Historias de Usuario

A continuación se presentan las Historias de Usuario desarrolladas bajo el estándar `Como [rol] quiero [acción] para [beneficio]` junto con sus respectivos criterios de aceptación (formato Gherkin/Checklist).

---

### HU-01: Autenticación de Usuario con Google
* **Como:** Propietaria (Sandra) o Colaborador de ventas (Joel).
* **Quiero:** Iniciar sesión en la plataforma utilizando mi cuenta personal de Google.
* **Para:** Acceder de forma segura al sistema sin necesidad de memorizar contraseñas adicionales.

**Criterios de Aceptación:**
* **Dado** que el usuario está en la pantalla de inicio de sesión, **cuando** hace clic en "Continuar con Google", **entonces** el sistema redirige al flujo oficial de Google OAuth.
* Si el correo de Google pertenece a la propietaria o a un colaborador autorizado, se le concede acceso al panel del sistema.
* Si el correo no está registrado como autorizado, se deniega el acceso y se muestra un mensaje informativo.

---

### HU-02: Registro y Carga de Prendas (CRUD - Crear)
* **Como:** Colaborador del almacén (Joel).
* **Quiero:** Registrar una nueva prenda ingresando su nombre, categoría, precio de costo, precio de venta, variante (talla/color) e imagen.
* **Para:** Mantener el catálogo del almacén actualizado inmediatamente cuando llega mercancía nueva.

**Criterios de Aceptación:**
* Todos los campos obligatorios (nombre, costo, precio venta, stock inicial) deben validarse antes de guardar.
* Permite cargar una imagen representativa de la prenda.
* El sistema guarda el producto en la base de datos de MongoDB y muestra una confirmación visual.

---

### HU-03: Escaneo y Asignación de Código de Barras por Cámara Móvil
* **Como:** Colaborador del almacén (Joel).
* **Quiero:** Escanear el código de barras o QR de una etiqueta usando la cámara de mi teléfono móvil para asociarlo a una prenda.
* **Para:** Agilizar la catalogación de la mercancía sin tener que comprar un lector de códigos de barras físico.

**Criterios de Aceptación:**
* Al activar la función de escáner en la web, se solicitan permisos para usar la cámara del dispositivo.
* Al enfocar la etiqueta, el sistema decodifica el valor del código al instante.
* Si el código ya existe, despliega la información actual de la prenda; si es nuevo, permite vincularlo al formulario de creación.

---

### HU-04: Búsqueda Ágil y Filtros de Inventario (CRUD - Consultar)
* **Como:** Colaborador de ventas (Joel).
* **Quiero:** Buscar prendas mediante el escáner móvil o filtrando por nombre, categoría y talla.
* **Para:** Confirmar de inmediato a un cliente si hay disponibilidad de una prenda o talla específica.

**Criterios de Aceptación:**
* Escanear el código de una prenda muestra de inmediato su ficha con el stock disponible.
* El campo de búsqueda por texto filtra productos en tiempo real a medida que se escribe.
* Permite combinar filtros (ej. ver únicamente "Pantalones" en talla "M").

---

### HU-05: Punto de Venta y Cobro en Efectivo (POS)
* **Como:** Colaborador de ventas (Joel).
* **Quiero:** Añadir prendas al carrito escaneándolas con el celular, ingresar el monto recibido en efectivo y presionar un botón de cobro.
* **Para:** Calcular automáticamente el cambio a entregar al cliente y descontar el stock vendido al instante.

**Criterios de Aceptación:**
* Se pueden escanear múltiples etiquetas consecutivas para agregarlas al carrito de compra.
* El sistema incluye botones de acceso rápido para billetes comunes ($20.000, $50.000, $100.000) para calcular la devuelta/cambio automáticamente.
* Al confirmar la transacción, las unidades vendidas se restan de inmediato de la base de datos de inventario.

---

### HU-06: Arqueo Diario y Cierre de Caja
* **Como:** Propietaria del almacén (Sandra).
* **Quiero:** Realizar un cierre de caja al final de la jornada ingresando el dinero en efectivo contado en físico.
* **Para:** Comparar el dinero real en caja contra el registrado por el sistema durante las ventas del día y detectar descuadres fácilmente.

**Criterios de Aceptación:**
* El sistema calcula la suma total del dinero que debería haber en caja basado en las ventas del día.
* La propietaria ingresa el dinero físico contado y el sistema indica si hay sobrante, faltante o si el balance es exacto.
* Se guarda un registro histórico del cierre indicando fecha, hora y persona que realizó el arqueo.

---

### HU-07: Visualización de Balances y Métricas de Ventas
* **Como:** Propietaria del almacén (Sandra).
* **Quiero:** Consultar un panel de métricas con las ganancias brutas, prendas más vendidas y alertas de mercancía por agotarse.
* **Para:** Saber qué prendas volver a comprar al proveedor y evaluar las ganancias reales del negocio sin hacer cálculos manuales.

**Criterios de Aceptación:**
* Muestra el balance de ganancia bruta ($Ingresos Totales - Costo de Prendas Vendidas$).
* Presenta una lista visual con los productos de mayor rotación (los más vendidos).
* Genera una alerta o indicador de color cuando el stock de una prenda llega a un nivel crítico (ej. menos de 2 unidades).