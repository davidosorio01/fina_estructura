# Sistema de Gestión de Inventario para PyMEs

Sistema de gestión de inventario por consola desarrollado en Python 3.10+. Está diseñado para pequeñas y medianas empresas que necesitan controlar stock, registrar movimientos, gestionar pedidos y generar órdenes de compra, todo desde la terminal y sin dependencias externas.


## Funcionalidades

### Productos
Permite crear, modificar, eliminar y consultar productos. Cada producto tiene un código único, categoría, unidad base (g, ml, m, unidades), existencias, precio, stock mínimo, stock máximo y consumo diario promedio. El sistema calcula automáticamente los días de cobertura y avisa cuando hay bajo stock o exceso.

### Unidades de empaque por proveedor
Resuelve el problema de que cada proveedor vende en unidades distintas. Por ejemplo, el aceite de oliva se almacena internamente en `ml`, pero un proveedor lo vende en botellas de 500 ml y otro en galones de 3785 ml. Se registra el factor de conversión de cada empaque y el sistema convierte automáticamente al registrar entradas. También permite comparar el precio por unidad base entre proveedores para elegir el más conveniente.

### Control de inventario
Registra entradas y salidas de stock. Las entradas se pueden hacer en unidad base o directamente en la unidad de empaque del proveedor. Las salidas descuentan el stock y actualizan el registro de consumo diario real. Si al registrar una salida el stock queda por debajo del mínimo, el sistema lanza una alerta.

### Pedidos
Cola de pedidos pendientes con soporte de prioridad. Los pedidos normales se agregan al final de la cola (FIFO) y los urgentes se insertan al frente. Se pueden ver los pedidos pendientes y atenderlos en orden.

### Reportes
- Productos con bajo stock o exceso de stock
- Historial de movimientos, filtrable por producto, tipo (entrada/salida) y cantidad
- Ranking de productos más vendidos
- Consumo diario: compara el valor configurado contra el promedio real registrado
- Resumen general: total de productos, valor del inventario, movimientos, pedidos pendientes, etc.
- Acciones recientes del sistema (últimas operaciones realizadas)

### Orden de compra
Genera un archivo `orden_compra.csv` con los productos que necesitan reposición. Para cada uno selecciona automáticamente el proveedor con mejor precio por unidad base, calcula cuántos empaques pedir (redondeando hacia arriba) y estima el costo total.

### Conversión de unidades
Incluye conversiones predefinidas (kg↔g, L↔ml, m↔cm) y permite agregar equivalencias personalizadas. Las conversiones son bidireccionales.

---

## Organización del código
Las clases principales son:

- `Producto` — Representa un artículo del inventario con todos sus atributos y métodos de consulta.
- `UnidadEmpaque` — Define cómo un proveedor vende un producto y su equivalencia en unidad base.
- `ConversorUnidades` — Gestiona las conversiones entre unidades de medida.
- `MovimientoInventario` — Registro de cada entrada o salida de stock.
- `HistorialAcciones` — Pila LIFO con las últimas acciones realizadas en el sistema.
- `GestorPedidos` — Cola FIFO de pedidos pendientes con soporte de urgencia.
- `RegistroConsumo` — Registra el consumo diario real por producto para calcular promedios.
- `Inventario` — Clase principal que integra todo lo anterior y expone todas las operaciones del sistema.
