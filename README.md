# Post-Mortem: Caída de la plataforma
# Post-Mortem: Caída de la plataforma en el lanzamiento del celular "Alpha X-20"

### 📋 Contexto del Proyecto
Nuestra empresa de venta de telefonía móvil planificó una campaña de gran impacto comercial: el lanzamiento exclusivo del celular Alpha X-20. Para incentivar las visitas, se ofreció un 40% de descuento directo en la página web para las primeras 500 compras confirmadas. La campaña de marketing fue un éxito rotundo en convocatoria, atrayendo picos masivos de usuarios simultáneos en los primeros minutos de la preventa.

### ⚠️ El Problema Técnico Enfrentado
Exactamente a los dos minutos de comenzar el evento, el botón de "Comprar / Añadir al carrito" dejó de responder. Los usuarios visualizaron una página en blanco con el error 504 Gateway Timeout.

**Detalle del impacto:**
* La plataforma comercial estuvo inoperable durante 45 minutos, bloqueando por completo las ventas de la compañía.
* Los clientes expresaron quejas masivas en canales de atención y redes sociales.
* **Causa raíz del problema:** Cada vez que una persona hacía clic en el botón de compra, el sistema iba hasta el fondo de la base de datos principal a preguntar si todavía quedaba stock disponible. Al recibir miles de clics en el mismo segundo, la base de datos se saturó de preguntas simultáneas, se quedó sin memoria y colapsó por completo, apagando la web.

### 🛠️ Acciones Tomadas (Resolución del Incidente)
El equipo activó un plan de contingencia técnico estructurado bajo la metodología post-mortem (análisis sin buscar culpables):
1. **Ampliación de potencia inmediata:** Se subió la capacidad de los servidores en la nube de forma manual y temporal para darle más "aire" al sistema y lograr revivir la página web en 45 minutos.
2. **Implementación de Memoria Caché:** Se modificó la programación del botón de compra. En vez de ir a la base de datos central a revisar el stock en cada clic, ahora el sistema lee una memoria intermedia ultra-rápida (llamada Caché). Esto redujo el esfuerzo del servidor en un 90%.
3. **Regulación de tráfico:** Se instaló una fila virtual temporal para que el resto de los compradores ingresara en tandas ordenadas durante el día del lanzamiento.

### 💡 Aprendizajes y Acciones Preventivas para el Futuro
* **Simulaciones de estrés obligatorias:** Antes de cualquier lanzamiento importante de teléfonos o eventos de descuento masivos, el equipo técnico deberá realizar pruebas de carga simulando 10.000 usuarios haciendo clic a la vez en un entorno controlado.
* **Alertas automáticas:** Se configuraron alertas visuales para que el equipo reciba un aviso en sus teléfonos si el servidor supera el 75% de su capacidad operativa, permitiendo actuar antes de que la página llegue a caerse.
