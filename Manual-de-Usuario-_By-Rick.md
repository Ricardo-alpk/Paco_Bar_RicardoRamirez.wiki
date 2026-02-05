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
| **Contacto Técnico** | ricardo.man.ramirez@gmail.com |
| **Plataforma** | Android / iOS / Browsers|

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
<img width="791" height="551" alt="image" src="https://github.com/user-attachments/assets/c200165a-7337-4e31-8905-55c2e2d4b3f2" />


Al abrir la aplicación, accederás al **Listado de Pedidos Activos**.

* **Visualización:** Verás una lista con todas las mesas que tienen pedidos abiertos.
* **Información rápida:** Cada tarjeta muestra el nombre de la mesa, el número total de productos y el importe acumulado en euros (€).
* **Acción Principal:** En la esquina inferior derecha encontrarás un botón flotante con el símbolo `+`.
    * *Truco:* Si mantienes pulsado el botón, aparecerá una ayuda (**Tooltip**) indicando "Crear nuevo pedido".

### 2.2. Crear un Nuevo Pedido
<img width="168" height="119" alt="image" src="https://github.com/user-attachments/assets/f9eeda29-f0b5-4708-8521-d8a349f56273" />


Al pulsar el botón `+`, accederás al formulario de creación:

<img width="782" height="129" alt="image" src="https://github.com/user-attachments/assets/5fd81377-9732-4234-91f4-1796aafa7e58" />

1.  **Nombre de la Mesa:** Escribe el identificador (Ej: "Mesa 5", "Terraza 1").

    * *Nota:* Si intentas guardar sin poner nombre, el campo se marcará en **rojo** para avisarte.
<img width="786" height="50" alt="image" src="https://github.com/user-attachments/assets/081279e5-814c-421e-ae08-c0d1ed9e976b" />

2.  **Añadir Productos:** Pulsa el botón "Añadir productos" para ir a la carta.
<img width="271" height="94" alt="image" src="https://github.com/user-attachments/assets/42399859-fd06-41e1-832c-8345362671b3" />


### 2.3. Selección de Productos
<img width="782" height="549" alt="image" src="https://github.com/user-attachments/assets/d4def0d6-9e1c-4361-9f2e-3e1fb5685c8c" />


En esta pantalla verás toda la oferta gastronómica del bar (Bebidas, Tapas, Raciones):

* **Añadir cantidad:** Pulsa el botón `(+)` a la derecha del producto.
<img width="134" height="84" alt="image" src="https://github.com/user-attachments/assets/5dfdf9f3-1e3d-4b8b-b5d8-85177ceb1108" />

* **Restar cantidad:** Pulsa el botón `(-)` para disminuir. Si la cantidad llega a 0, el producto se desmarca.
<img width="140" height="84" alt="image" src="https://github.com/user-attachments/assets/6be57230-de63-4d07-8ab0-b6fb61978118" />

* **Ayudas:** Mantén pulsados los botones para ver qué hace cada uno gracias a los Tooltips integrados.
* **Confirmar:** Una vez termines, pulsa **"Confirmar"** abajo a la derecha.
<img width="781" height="72" alt="image" src="https://github.com/user-attachments/assets/f862423f-0d43-4554-9593-1b65ac67473a" />


Al volver a la pantalla anterior, verás un mensaje (**Snackbar**) confirmando cuántos productos se han actualizado (Ej: *"Se han actualizado 3 productos"*).
<img width="330" height="67" alt="image" src="https://github.com/user-attachments/assets/08e710a1-e787-4cdc-b7cf-b60db2701c7d" />


### 2.4. Confirmación y Guardado

Antes de finalizar, verás el resumen en pantalla con el **Total Estimado** resaltado en azul.
<img width="783" height="68" alt="image" src="https://github.com/user-attachments/assets/047977bd-e336-49c6-851e-7c5ac55f8aa2" />


* **Ver Resumen:** Puedes pulsar en "Ver resumen" para una vista detallada de solo lectura.
<img width="216" height="87" alt="image" src="https://github.com/user-attachments/assets/5573650e-0cf4-4aff-8549-09a6e7a9c1ec" />
<img width="779" height="552" alt="image" src="https://github.com/user-attachments/assets/a6dadf34-4ed5-4c5c-9598-af9d3b2a6ee9" />


* **Guardar:** Pulsa el botón azul **"Guardar Pedido"**.
<img width="385" height="111" alt="image" src="https://github.com/user-attachments/assets/32304957-7bb0-4a36-a923-3c91e107af8f" />

    * Si todo está correcto, verás un mensaje verde: *"Pedido guardado correctamente"*.
    * Si falta algún dato, verás un mensaje rojo indicando el error.

---

## 3. Preguntas Frecuentes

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
* Lunes a Viernes: 09:00 - 09:01
* Sábados: 10:00 - 10:01

**Canales de comunicación:**
* **Email:** soporte@pacobarricardo.app
* **Teléfono:** +34 333 333 333
* **Oficinas:** C/ Desarrollo serio, 23. Planta 8.

> **Nota:** Para reportar bugs, por favor indica la versión de la app y el modelo de tu dispositivo móvil.