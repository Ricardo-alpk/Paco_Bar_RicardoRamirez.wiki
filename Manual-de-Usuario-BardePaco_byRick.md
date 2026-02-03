# Manual de Usuario - Paco Bar

> **Versión del documento:** 1.0.0  
> **Fecha de actualización:** 03/02/2026  
> **Estado:** Final  

---

## Ficha Técnica

| Concepto | Detalle |
| :--- | :--- |
| **Aplicación** | Paco Bar App |
| **Versión App** | 1.0.0+1 |
| **Desarrollado por** | Ricardo Ramirez |
| **Contacto Técnico** | ricardo.man.ramirez.com |
| **Plataforma** | Android / iOS |

---

## Índice de Contenidos

1. [Introducción](#1-introducción)
2. [Guía de Uso](#2-guía-de-uso-paso-a-paso)
    * [Pantalla de Inicio](#21-pantalla-de-inicio)
    * [Crear un Nuevo Pedido](#22-crear-un-nuevo-pedido)
    * [Selección de Productos](#23-selección-de-productos)
    * [Confirmación y Guardado](#24-confirmación-y-guardado)
3. [Preguntas Frecuentes (FAQ)](#3-preguntas-frecuentes-faq)
4. [Contacto y Soporte](#4-contacto-y-soporte)

---

## 1. Introducción

**Paco Bar** es una herramienta diseñada para agilizar la toma de comandas en entornos de hostelería. Permite a los camareros gestionar mesas, añadir productos de forma rápida y calcular el total de la cuenta automáticamente, eliminando los errores de cálculo manual.

Su interfaz está optimizada para el uso táctil rápido, incorporando ayudas visuales (**Tooltips**) y mensajes de confirmación (**Snackbars**) para asegurar que cada pedido se guarda correctamente.

---

## 2. Guía de Uso Paso a Paso

### 2.1. Pantalla de Inicio

Al abrir la aplicación, accederás al **Listado de Pedidos Activos**.

* **Visualización:** Verás una lista con todas las mesas que tienen pedidos abiertos.
* **Información rápida:** Cada tarjeta muestra el nombre de la mesa, el número total de productos y el importe acumulado en euros (€).
* **Acción Principal:** En la esquina inferior derecha encontrarás un botón flotante con el símbolo `+`.
    * *Truco:* Si mantienes pulsado el botón, aparecerá una ayuda (**Tooltip**) indicando "Crear nuevo pedido".

### 2.2. Crear un Nuevo Pedido

Al pulsar el botón `+`, accederás al formulario de creación:

1.  **Nombre de la Mesa:** Escribe el identificador (Ej: "Mesa 5", "Terraza 1").
    * *Nota:* Si intentas guardar sin poner nombre, el campo se marcará en **rojo** para avisarte.
2.  **Añadir Productos:** Pulsa el botón "Añadir productos" para ir a la carta.

### 2.3. Selección de Productos

En esta pantalla verás toda la oferta gastronómica del bar (Bebidas, Tapas, Raciones):

* **Añadir cantidad:** Pulsa el botón `(+)` a la derecha del producto.
* **Restar cantidad:** Pulsa el botón `(-)` para disminuir. Si la cantidad llega a 0, el producto se desmarca.
* **Ayudas:** Mantén pulsados los botones para ver qué hace cada uno gracias a los Tooltips integrados.
* **Confirmar:** Una vez termines, pulsa **"Confirmar"** abajo a la derecha.

Al volver a la pantalla anterior, verás un mensaje (**Snackbar**) confirmando cuántos productos se han actualizado (Ej: *"Se han actualizado 3 productos"*).

### 2.4. Confirmación y Guardado

Antes de finalizar, verás el resumen en pantalla con el **Total Estimado** resaltado en azul.

* **Ver Resumen:** Puedes pulsar en "Ver resumen" para una vista detallada de solo lectura.
* **Guardar:** Pulsa el botón azul **"Guardar Pedido"**.
    * Si todo está correcto, verás un mensaje verde: *"Pedido guardado correctamente"*.
    * Si falta algún dato, verás un mensaje rojo indicando el error.

---

## 3. Preguntas Frecuentes (FAQ)

### ¿Qué hago si me equivoco al poner el nombre de la mesa?
Actualmente, los pedidos guardados son definitivos en la lista. Deberás crear un nuevo pedido con el nombre correcto. Estamos trabajando en la función de edición para la próxima versión (v1.1).

### ¿Por qué no me deja guardar el pedido?
El sistema de validación requiere dos condiciones obligatorias:
1.  Que el campo "Mesa" no esté vacío.
2.  Que hayas seleccionado al menos 1 producto de la carta.
Si falta alguna de las dos, aparecerá un aviso en la parte inferior de la pantalla.

### ¿Cómo sé si un botón hace algo especial?
La aplicación utiliza un sistema de **Tooltips**. Si tienes duda sobre un icono, mantén el dedo pulsado sobre él durante un segundo y aparecerá un texto explicativo.

### ¿La aplicación funciona sin internet?
Sí, **Paco Bar** funciona totalmente en local. Los datos se guardan en la memoria temporal del dispositivo mientras la aplicación está abierta.

---

## 4. Contacto y Soporte

Si encuentras algún error bloqueante o necesitas formación para el personal nuevo, puedes contactar con el equipo de soporte técnico.

**Horario de Atención:**
* Lunes a Viernes: 09:00 - 18:00
* Sábados: 10:00 - 14:00

**Canales de comunicación:**
* **Email:** soporte@pacobarricardo.app
* **Teléfono:** +34 333 333 333
* **Oficinas:** C/ Desarrollo Serio, 42. Planta 1.

> **Nota:** Para reportar bugs, por favor indica la versión de la app y el modelo de tu dispositivo móvil, ya que tal vez es tu culpa.