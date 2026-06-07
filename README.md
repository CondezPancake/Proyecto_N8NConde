# DeliveryBot — Proyecto n8n + Telegram + Google Sheets

**Autor del proyecto:** Conde  
**Nombre del workflow:** Proyecto N8N Conde  
**Tipo de proyecto:** Bot de delivery automatizado  
**Estado:** Proyecto funcional y finalizado para entrega académica  
**Versiones trabajadas:** 413 versiones hasta llegar a la versión final funcional

---

## Descripción general

**DeliveryBot** es un bot de pedidos desarrollado en **n8n**, conectado con **Telegram** y **Google Sheets**, que permite simular el funcionamiento básico de un sistema de delivery.

El usuario puede iniciar una conversación con el bot, elegir una categoría de productos, seleccionar productos disponibles, indicar cantidades, armar un carrito, confirmar o cancelar el pedido, consultar su historial y revisar el estado de sus pedidos.

El administrador puede consultar reportes, recibir avisos de nuevos pedidos y cambiar el estado de los pedidos usando comandos desde Telegram.

Este proyecto fue desarrollado de forma progresiva, fase por fase, corrigiendo errores, validando flujos reales y consolidando una versión final estable.

---

## Tecnologías utilizadas

- **n8n**: automatización del flujo principal.
- **Telegram Bot API**: interacción con clientes y administrador.
- **Google Sheets**: base de datos del proyecto.
- **JavaScript en nodos Code de n8n**: validaciones, lógica de carrito, reportes, estados e historial.
- **GitHub**: documentación y presentación final del proyecto.

---

## ¿Qué hace el proyecto?

DeliveryBot permite:

- Mostrar un menú digital por categorías.
- Leer productos desde una hoja `MENU` en Google Sheets.
- Validar stock disponible antes de agregar productos.
- Agregar productos al carrito.
- Calcular subtotales y total del pedido.
- Confirmar pedidos.
- Cancelar pedidos.
- Limpiar el carrito después de confirmar o cancelar.
- Guardar pedidos en la hoja `PEDIDOS`.
- Actualizar inventario automáticamente.
- Consultar historial de pedidos.
- Consultar estado de un pedido.
- Cambiar estados desde un comando de administrador.
- Generar reportes del día.
- Mostrar comandos de ayuda para clientes y administrador.

---

## Base de datos utilizada

La base de datos fue construida en Google Sheets con las siguientes hojas:

### `MENU`

Contiene los productos disponibles:

- ID del producto
- Nombre
- Categoría
- Precio
- Descripción
- Stock

### `PEDIDOS`

Registra los pedidos confirmados:

- ID del pedido
- ID del usuario
- Detalles del pedido
- Total pagado
- Estado
- Fecha

### `USUARIOS`

Hoja prevista para almacenar información relacionada con usuarios.

### `SESSIONS`

Permite manejar el estado temporal del usuario durante la conversación:

- Usuario activo
- Pantalla actual
- Categoría actual
- Producto pendiente
- Precio pendiente
- Carrito temporal
- Última actualización

---

## Comandos disponibles

### Comandos para clientes

```text
/start
```
Inicia el bot y muestra el menú principal.

```text
/ayuda
```
Muestra la guía rápida de uso.

```text
/historial
```
Muestra los últimos pedidos realizados por el cliente.

```text
/miestado PED-123456789
```
Consulta el estado de un pedido específico.

También puede escribir directamente:

```text
bebidas
comidas
snacks
```

---

### Comandos para administrador

```text
/admin
```
Muestra los comandos disponibles para el administrador.

```text
/reporte
```
Genera el reporte del día.

```text
/estado PED-123456789 EN_PREPARACION
```
Cambia el estado de un pedido.

Estados permitidos:

```text
RECIBIDO
EN_PREPARACION
EN_CAMINO
ENTREGADO
CANCELADO
```

Ejemplos:

```text
/estado PED-123456789 EN_PREPARACION
/estado PED-123456789 EN_CAMINO
/estado PED-123456789 ENTREGADO
/estado PED-123456789 CANCELADO
```

---

## Fases del proyecto

## Fase 0 — Preparación

**Estado:** Completada

Se configuró la infraestructura base:

- Bot de Telegram creado.
- Token obtenido.
- n8n configurado.
- Google Sheets conectado.
- Webhook funcional.

**Resultado:** Telegram puede enviar mensajes y n8n los recibe correctamente.

---

## Fase 1 — Modelo de datos

**Estado:** Completada

Se diseñó la estructura inicial de base de datos en Google Sheets:

- `MENU`
- `PEDIDOS`
- `USUARIOS`
- `SESSIONS`

**Resultado:** El proyecto cuenta con una base organizada para almacenar productos, pedidos, usuarios y sesiones.

---

## Fase 2 — Flujo principal de pedido

**Estado:** Completada

Se construyó el flujo principal del bot:

- Inicio del pedido.
- Selección de categoría.
- Visualización de productos.
- Selección de producto.
- Ingreso de cantidad.
- Validación de stock.
- Carrito temporal.
- Confirmación del pedido.
- Cancelación del pedido.
- Limpieza del carrito.
- Guardado del pedido.
- Actualización de inventario.

**Resultado:** El cliente puede hacer un pedido completo de inicio a fin.

---

## Fase 3 — Gestión de estados

**Estado:** Completada

Se implementó la gestión del ciclo de vida del pedido.

Estados trabajados:

- `RECIBIDO`
- `EN_PREPARACION`
- `EN_CAMINO`
- `ENTREGADO`
- `CANCELADO`

El administrador puede cambiar el estado de un pedido desde Telegram usando el comando:

```text
/estado ID_DEL_PEDIDO NUEVO_ESTADO
```

**Resultado:** El pedido puede avanzar por sus diferentes estados operativos.

---

## Fase 4 — Notificaciones

**Estado:** Completada

Se implementaron notificaciones automáticas para:

- Cliente al confirmar pedido.
- Cliente al cancelar pedido.
- Administrador al recibir un nuevo pedido.
- Administrador al cambiar estado.
- Cliente cuando cambia el estado de su pedido.

**Resultado:** El cliente y el administrador reciben información clave sin tener que revisar manualmente la base de datos.

---

## Fase 5 — Historial

**Estado:** Completada

Se implementó el comando:

```text
/historial
```

Este permite al cliente consultar sus últimos pedidos registrados.

**Resultado:** El cliente puede ver pedidos anteriores desde Telegram.

---

## Fase 6 — Reportes

**Estado:** Completada

Se implementó el comando:

```text
/reporte
```

El reporte permite consultar información del día, incluyendo:

- Ventas del día.
- Número total de pedidos.
- Pedidos por estado.
- Producto más vendido.
- Métricas básicas del funcionamiento.

**Resultado:** El administrador puede revisar un resumen operativo desde Telegram.

---

## Fase 7 — Pruebas finales

**Estado:** Completada

En esta fase se validó el funcionamiento completo del proyecto con casos reales.

Pruebas realizadas:

- Pedido normal.
- Pedido con varios productos.
- Pedido cancelado.
- Pedido nuevo después de confirmar.
- Pedido nuevo después de cancelar.
- Validación de stock insuficiente.
- Historial de pedidos.
- Consulta de estado.
- Cambio de estado por administrador.
- Notificación al cliente.
- Notificación al administrador.
- Reporte del día.
- Ayuda para cliente.
- Ayuda para administrador.

**Evidencia visual:** En esta sección se agregarán **14 capturas del funcionamiento** y **4 fotos de la base de datos** como soporte visual del proyecto.

---

## Evidencias — Capturas del funcionamiento

<img src="https://i.ibb.co/8LqRXmXc/FUNCIONAMIENTO-1.png" alt="FUNCIONAMIENTO 1" border="0">
<img src="https://i.ibb.co/yBnQg7G6/FUNCIONAMIENTO-2.png" alt="FUNCIONAMIENTO 2" border="0">
<img src="https://i.ibb.co/7NSkCFGt/FUNCIONAMIENTO-3.png" alt="FUNCIONAMIENTO 3" border="0">
<img src="https://i.ibb.co/DPWGTCQM/FUNCIONAMIENTO-4.png" alt="FUNCIONAMIENTO 4" border="0">
<img src="https://i.ibb.co/1cgK3Lh/FUNCIONAMIENTO-5.png" alt="FUNCIONAMIENTO 5" border="0">
<img src="https://i.ibb.co/Ng8Xc53q/FUNCIONAMIENTO-6.png" alt="FUNCIONAMIENTO 6" border="0">
<img src="https://i.ibb.co/mr4mKTt0/FUNCIONAMIENTO-7.png" alt="FUNCIONAMIENTO 7" border="0">
<img src="https://i.ibb.co/1YqBDJfq/FUNCIONAMIENTO-8.png" alt="FUNCIONAMIENTO 8" border="0">
<img src="https://i.ibb.co/sv2dSTQV/FUNCIONAMIENTO-9.png" alt="FUNCIONAMIENTO 9" border="0">
<img src="https://i.ibb.co/5xMHkHFw/FUNCIONAMIENTO-10.png" alt="FUNCIONAMIENTO 10" border="0">
<img src="https://i.ibb.co/5xnwmzZD/FUNCIONAMIENTO-11.png" alt="FUNCIONAMIENTO 11" border="0">
<img src="https://i.ibb.co/3yZC2jB4/FUNCIONAMIENTO-12.png" alt="FUNCIONAMIENTO 12" border="0">
<img src="https://i.ibb.co/ZRjxbpHS/FUNCIONAMIENTO-13.png" alt="FUNCIONAMIENTO 13" border="0">
<img src="https://i.ibb.co/v4ktTL5y/FUNCIONAMIENTO-14.png" alt="FUNCIONAMIENTO 14" border="0">


## Evidencias — Base de datos

<img src="https://i.ibb.co/ZzZrqh4k/MENU-DB.png" alt="MENU DB" border="0">
<img src="https://i.ibb.co/d0006MhD/PEDIDOS-DB.png" alt="PEDIDOS DB" border="0">
<img src="https://i.ibb.co/MxJj8yTH/SESSIONS-DB.png" alt="SESSIONS DB" border="0">
<img src="https://i.ibb.co/HTx97xp9/USUARIOS-DB.png" alt="USUARIOS DB" border="0">
---

## Checklist de validaciones

### Infraestructura

- [x] Crear bot Telegram
- [x] Obtener Token
- [x] Configurar Webhook
- [x] Instalar/configurar n8n
- [x] Conectar Google Sheets

### Base de datos

- [x] Crear hoja `MENU`
- [x] Crear hoja `PEDIDOS`
- [x] Crear hoja `USUARIOS`
- [x] Crear hoja `SESSIONS`
- [x] Cargar productos de prueba

### Menú

- [x] Mostrar categorías
- [x] Mostrar productos
- [x] Mostrar precios

### Carrito

- [x] Agregar producto
- [x] Modificar cantidad
- [x] Eliminar o limpiar carrito mediante cancelación/finalización
- [x] Confirmar pedido

### Procesamiento

- [x] Validar stock
- [x] Calcular total
- [x] Generar ID de pedido
- [x] Guardar pedido
- [x] Actualizar inventario

### Estados

- [x] Estado `RECIBIDO`
- [x] Estado `EN_PREPARACION`
- [x] Estado `EN_CAMINO`
- [x] Estado `ENTREGADO`
- [x] Estado `CANCELADO`

### Notificaciones

- [x] Notificación al usuario
- [x] Notificación al administrador
- [x] Notificación por cambio de estado
- [x] Mensaje de ayuda para cliente
- [x] Mensaje de ayuda para administrador

### Historial

- [x] Consultar pedidos
- [x] Mostrar estado actual

### Reportes

- [x] Ventas del día
- [x] Total de pedidos
- [x] Producto más vendido
- [x] Categoría más vendida
- [x] Hora pico / métrica operativa básica

### Entrega

- [x] Capturas del funcionamiento
- [x] Fotos de la base de datos
- [x] README
- [x] Workflow exportado

---

## Validaciones finales realizadas

Antes de cerrar el proyecto se revisaron los siguientes puntos:

- El bot responde desde Telegram.
- n8n recibe correctamente los mensajes.
- Google Sheets guarda la información.
- El pedido se confirma correctamente.
- La cancelación limpia el carrito.
- Un pedido nuevo no arrastra pedidos anteriores.
- El stock se descuenta después de confirmar.
- Los pedidos se guardan correctamente en `PEDIDOS`.
- El administrador puede cambiar estados.
- El cliente puede consultar el estado de su pedido.
- El historial responde correctamente.
- El reporte del día funciona.
- Los comandos de ayuda orientan al cliente y al administrador.

---

## ¿Qué se aprendió con este proyecto?

Durante el desarrollo de DeliveryBot se aprendió a:

- Diseñar un flujo conversacional real en Telegram.
- Construir automatizaciones en n8n.
- Separar lógica por fases para evitar desorden.
- Usar Google Sheets como base de datos funcional.
- Manejar sesiones temporales para conservar el contexto del usuario.
- Validar entradas del cliente.
- Prevenir errores como carritos acumulados de pedidos anteriores.
- Validar stock antes de confirmar ventas.
- Guardar pedidos estructurados.
- Actualizar inventario automáticamente.
- Crear comandos de administrador.
- Generar reportes básicos.
- Documentar un proyecto técnico para GitHub.
- Corregir errores a partir de pruebas reales.

El proyecto también permitió entender que un bot funcional no depende solo de enviar mensajes, sino de manejar correctamente estados, sesiones, validaciones, persistencia y experiencia del usuario.

---

## Conclusión

DeliveryBot es un proyecto funcional de automatización para pedidos tipo delivery, desarrollado con n8n, Telegram y Google Sheets.

El proyecto fue construido en fases, pasando por infraestructura, base de datos, flujo de pedido, estados, notificaciones, historial, reportes y pruebas finales.

Después de múltiples iteraciones y aproximadamente **413 versiones de trabajo**, se logró una versión final estable, documentada y lista para presentar.

**Estado final:** Proyecto completado y listo para entregar.

---

## Autor

Proyecto desarrollado por **Conde**.

