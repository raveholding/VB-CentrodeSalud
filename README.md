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


## V27.45 · estética Vincular Business (29/11/2026)
- **Barra lateral nueva** en secciones claras y con íconos de color: Resumen · Agenda y turnos · Ventas y caja · Pacientes · Servicios y stock · **Finanzas** · Equipo · Turnero y web · Sistema. Sin duplicados.
- **«¿Qué querés hacer?»** arriba del Resumen: botones grandes para Vender, Nuevo turno, Sala de espera, Agenda, Caja, Historias clínicas, Pacientes y Finanzas.
- **Finanzas habilitado**: lo que entró y salió hoy, flujo de fondos con compromisos del local (alquiler, sueldos, insumos, servicios), a cobrar, a pagar, rentabilidad real (con el costo de insumos de cada servicio) y vista para el contador.
- **Cajas cerradas completas**: un corte Z sellado por día y por sucursal con medios de pago, retiros, pagos y diferencias de arqueo.
- Si se abre un **domingo** (local cerrado), la agenda muestra directamente el lunes y la sala de espera lo avisa.
