# VB · Centro de Salud (demo)

Demo del **Sistema VB** para consultorio médico general, consultorio odontológico y clínica profesional (multiespecialidad).

- Selector **Modo demo** arriba: Médico general · Odontológico · Clínica profesional.
- Sala de espera en vivo (agendado → confirmado → en sala → llamado → en atención → pendiente de cobro → cerrado), pantalla para la TV y sobrecupos autorizados.
- Historia clínica: alertas, antecedentes, evoluciones firmadas, signos vitales, odontograma por pieza y cara, recetas, órdenes, certificados, adjuntos y consentimientos.
- Coberturas con copago (en Vender se cobra sólo el copago), prestaciones por período, autorizaciones y débitos.
- Planes de tratamiento y presupuestos, insumos por práctica, liquidación de profesionales y tablero gerencial.

Usuario de prueba: **Administrador · 1111**. Datos de ejemplo.

El código fuente vive en `raveholding/VB-Demo-Salud.Estetica/fuente` (mismo motor de turnos). Esta página se genera con:

```
cd fuente && VB_MED=1 python3 build.py barber <destino>/index.html
```


## V27.46 · cobros, legales de la web y venta fraccionada (30/11/2026)
- **Vender fraccionado:** en Vender, cada renglón tiene «✂️ Fraccionar»: ¼, ½, ¾, otra fracción, por importe ($) o unidades sueltas del envase (cigarrillos, huevos, caramelos); el precio y el stock se descuentan en proporción.
- **Aviso de transferencias:** cuando una venta o cobro entra por transferencia o QR, el sistema confirma **por voz** y con **notificación** que la plata ya impactó (botón «💸 Cobros» con el historial, voz y notificaciones activables y «Simular transferencia»). En la demo la acreditación es simulada; en el sistema del cliente se conecta con su cuenta de Mercado Pago u otra billetera.
- **Pie de la web:** razón social, CUIT, condición frente al IVA, domicilio y contacto, con el **QR de Data Fiscal (F. 960/D de ARCA)** y el **botón de arrepentimiento** (Res. 424/2020): sin registrarse, entrega un código de identificación al instante y el pedido aparece en «💸 Cobros → Arrepentimientos». Los datos fiscales son de ejemplo.
- Módulo común en `tools/vb_comercio.js` con la configuración `tools/vb_comercio_cfg.js`; se aplica con `python3 tools/vb_comercio.py index.html` (incluido en el armado).

## V27.45 · estética Vincular Business (29/11/2026)
- **Barra lateral nueva** en secciones claras y con íconos de color: Resumen · Agenda y turnos · Ventas y caja · Pacientes · Servicios y stock · Equipo · Turnero y web · Sistema. Sin duplicados.
- **«¿Qué querés hacer?»** arriba del Resumen: botones grandes para Vender, Nuevo turno, Sala de espera, Agenda, Caja, Historias clínicas, Pacientes.
- **Cajas cerradas completas**: un corte Z sellado por día y por sucursal con medios de pago, retiros, pagos y diferencias de arqueo.
- Si se abre un **domingo** (local cerrado), la agenda muestra directamente el lunes y la sala de espera lo avisa.

## V27.47 · Escanear con el celular y sin control de edad
- **📷 Escanear** (botón flotante en el panel, en celular y tablet): lee códigos de barras (EAN, Code 128, etc.) y QR con la cámara y escribe el código en el campo que estabas usando (Vender, stock, ticket, patente, DNI, socio, cliente…) y lo confirma con Enter. Si no hay campo elegido usa el buscador de la pantalla. Linterna si el equipo la tiene y carga manual de respaldo. En Chrome/Android usa el lector del navegador; en iPhone carga un lector alternativo.
- **Sin verificación de edad ni horario de venta de alcohol** en la tienda online de las demos (queda solo en AlmacenRAVE). Se aplica en el armado (`vb_comercio.py`); para conservarla: `VB_EDAD=1`. La leyenda legal «Prohibida su venta a menores de 18 años» se mantiene donde hay bebidas alcohólicas (Ley 24.788).

## V27.49 · Botones flotantes ordenados
- Escanear 📷, Cobros 💸, «Cómo probar la demo» 💡 y el Asistente van en **una sola columna** abajo a la derecha, por encima de la barra inferior del celular y de la barra «Ver ticket y cobrar».
- En el celular son botones redondos de 44 px; se esconden mientras se desplaza la pantalla y mientras hay un diálogo abierto, y la página deja espacio abajo para que nada quede tapado. En compu el escáner aparece sólo en equipos táctiles.

## V27.49 · Vender más limpio
- **Renglón compacto:** nombre, cantidad con − y +, precio e importe en una línea; la categoría del renglón se oculta.
- **Fraccionar** aparece sólo en el renglón que estás editando, detrás del botón ✂️ (abierto si el renglón ya está fraccionado).
- **Compu:** el ticket es una columna fija; si hay muchos renglones se desplazan ellos y el **Total y «Cobrar» quedan siempre a la vista**.
- **Más acciones** (presupuesto, envío, ingreso y egreso de efectivo, pantalla del cliente, tickets en espera) plegadas debajo de «Cobrar».
- **Celular:** teclas F1–F12 y rubros en una fila deslizable, sin el texto de ayuda ni los avisos de impresora y lector, y barra «Ver ticket y cobrar» con el total.

## V27.49 · Mismo orden en todas las demos
- Al entrar al panel se abre **Resumen con «¿Qué querés hacer?»** (también en Centro de Salud y Gimnasio, que abrían en su tablero; el tablero sigue primero en su sección).
- El menú usa los mismos nombres: la web pública se llama **Tienda online**, **Carta online** (gastronomía), **Turnero online** (spa y salud) o **Web del gimnasio**; «Launch pad» pasa a **Primeros pasos**; la sección de clientes es **Clientes y fidelidad**; en Salud, **Gestión de caja** va primero en «Ventas y caja».

## V27.49 · Caja del día con movimiento y listas cómodas en el celular
- En la demo, la **caja abierta arranca a la mañana** y las ventas de ejemplo de hoy quedan dentro del turno, con un ingreso y un egreso de ejemplo: «Gestión de caja» muestra ventas, ticket promedio y efectivo esperado en lugar de ceros. Se hace una sola vez por juego de datos de ejemplo y nunca toca ventas reales.
- En el celular, las pestañas de categorías (Stock, Precios…) van en una fila deslizable en lugar de ocupar media pantalla.

## V27.49 · Productos sin foto con ícono
- En Vender, los productos que no tienen foto muestran un **ícono del producto sobre un color suave** (🧉 yerba, 🍷 vino, ⌚ reloj, 🧢 gorra…) en lugar del carrito gris. Si no hay ícono para ese producto, va la inicial. Es sólo visual: no cambia los datos.

## V27.64 · estética final de Vincular Business (06/12/2026)
- Diseño negro y naranja como el Punto de Venta gratis y AlmacenRAVE; Configuración con secciones a la izquierda y filas con interruptores.
- **Funciones que se prenden y apagan** (Configuración → Funciones): cobros digitales, recargos y descuentos por medio de pago, fiado y cuenta corriente y huella.
- Plan VB Crecer; el asistente de voz e IA queda para VB Total.
- Se aplica con `python3 <AlmacenRAVE>/tools/demos/vb_final.py mayorista index.html` (idempotente).

## Mejoras de Vincular Business (24/12/2026)
- Al marcar un artículo (toque, buscador o lector) el sistema pasa **siempre directo a la cantidad**; con Enter vuelve al buscador. En el celular aparece la barra de cantidad con − y +.
- Menú lateral que se pliega solo o queda fijo, y barra superior con botones parejos. No cambia funciones ni datos.
- Es una capa al final de `index.html` (`<script id="vb-mejoras">`). **Después de cada armado** hay que volver a aplicarla: `python3 <AlmacenRAVE>/tools/mejoras/inyectar.py index.html --sin-barra` (repetible).
- Corregido: el cartel «Caja abierta · Operativo» se duplicaba en cada pantalla y la página se volvía cada vez más lenta.

## Control de caja (25/12/2026)
- Cierre ciego: quien atiende cuenta y entrega la caja sin ver ventas ni lo esperado (un solo recuento); el dueño o el encargado la revisa y la sella en «Control de caja».
- Queda registro de lo que se quita de un ticket, los tickets borrados, los descartados en pausa y lo que quedó cargado al cerrar el sistema, con un resumen por empleado.
- Rebajas grandes con permiso del encargado, conteo del día y pérdidas del mes. Se ajusta en Control de caja → Ajustes; se apaga en Módulos.
- Está en la capa `vb-mejoras`: al repetir `inyectar.py` sumar `--control`.
