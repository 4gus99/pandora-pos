# Módulos MVP — Pandora POS

## Objetivo

Definir los módulos mínimos para una primera versión vendible.

## 1. Login

Funciones:

- Iniciar sesión.
- Cerrar sesión.
- Mantener sesión.
- Usuario administrador inicial.

Más adelante:

- Dueño.
- Encargado.
- Cajero.
- Contador.

## 2. Dashboard

Debe mostrar:

- Ventas de hoy.
- Total vendido.
- Cantidad de ventas.
- Estado de caja.
- Últimas ventas.
- Productos con bajo stock.
- Gastos recientes.

Objetivo:

El dueño debe entender el estado del negocio en menos de 10 segundos.

## 3. Nueva venta

Debe permitir:

- Buscar producto.
- Agregar producto al carrito.
- Modificar cantidad.
- Aplicar descuento.
- Elegir cliente.
- Vender sin cliente.
- Elegir medio de pago.
- Usar pago mixto.
- Confirmar venta.
- Generar ticket interno.

Medios de pago:

- Efectivo.
- Débito.
- Crédito.
- Transferencia.
- QR.
- Mixto.

## 4. Caja

Debe permitir:

- Abrir caja.
- Elegir turno.
- Ingresar monto inicial.
- Registrar egresos.
- Ver ventas del turno.
- Ver total por medio de pago.
- Cerrar caja.
- Registrar monto real contado.
- Calcular diferencia.

Turnos iniciales:

- Mañana.
- Tarde.
- Noche.

## 5. Historial de ventas

Debe permitir:

- Ver ventas.
- Filtrar por fecha.
- Filtrar por medio de pago.
- Ver detalle de venta.
- Exportar ventas.

Más adelante:

- Anular venta.
- Devoluciones.
- Auditoría de modificaciones.

## 6. Productos

Debe permitir:

- Crear producto.
- Editar producto.
- Desactivar producto.
- Buscar producto.
- Categorizar producto.
- Definir precio de costo.
- Definir precio de venta.
- Definir stock.

Campos mínimos:

- Nombre.
- Código.
- Categoría.
- Precio de costo.
- Precio de venta.
- Stock actual.
- Stock mínimo.
- Estado.

## 7. Clientes

Debe permitir:

- Crear cliente.
- Buscar cliente.
- Editar cliente.
- Ver historial de compras.

Campos mínimos:

- Nombre.
- Teléfono.
- DNI/CUIT opcional.
- Dirección opcional.
- Observación.

## 8. Gastos

Debe permitir:

- Registrar gasto.
- Categorizar gasto.
- Elegir medio de pago.
- Agregar proveedor opcional.
- Ver gastos por mes.

Categorías iniciales:

- Alquiler.
- Luz.
- Agua.
- Internet.
- Sueldos.
- Proveedor.
- Impuestos.
- Mantenimiento.
- Varios.

## 9. Reportes

Debe mostrar:

- Ventas por día.
- Ventas por mes.
- Ventas por medio de pago.
- Productos más vendidos.
- Gastos por categoría.
- Ganancia estimada.
- Cierre mensual.

Exportaciones futuras:

- PDF.
- Excel.
- CSV.

## 10. Configuración

Debe permitir:

- Nombre del comercio.
- CUIT.
- Dirección.
- Teléfono.
- Logo.
- Moneda.
- Medios de pago activos.
- Turnos activos.

Más adelante:

- Sucursales.
- Cajas.
- Usuarios.
- Permisos.
- Integraciones.
