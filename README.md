# Control de horarios

Aplicación web sencilla en español para que Camila, Zarah, Harold y Nicolas registren entradas y salidas, consulten horas regulares y extra, y obtengan un estimado de pago.

## Uso

1. Abre `index.html` en un navegador moderno.
2. En **Configuración de pago**, ingresa la tarifa por hora de cada persona y ajusta las horas regulares por turno y el multiplicador de horas extra a las reglas laborales aplicables. Guarda la configuración.
3. Cada trabajador pulsa **Marcar entrada** al comenzar y **Marcar salida** al terminar.
4. Selecciona las fechas del período para revisar el resumen. **Exportar CSV** descarga los turnos cerrados.

## Alcance y limitaciones

- La aplicación guarda registros y configuración en `localStorage` del navegador actual: no tiene servidor, cuentas, sincronización entre dispositivos ni copias de seguridad automáticas. Exporta el CSV regularmente y conserva el dispositivo seguro.
- Para cada turno cerrado, las horas regulares son hasta el límite configurado y las horas extra son el excedente. El cálculo de pago usa la tarifa ingresada y el multiplicador configurado.
- Es un prototipo de control, no un sistema de nómina legal. No calcula descansos, turnos divididos, recargos nocturnos/festivos, impuestos, reglas por período de pago ni requisitos locales. Confirma la normativa de tu país y ajusta el método antes de usarlo para pagar salarios.
- No se puede editar ni borrar un turno desde la interfaz; conserva exportaciones como respaldo.

Se puede publicar como sitio estático, por ejemplo con GitHub Pages, después de habilitar Pages en la configuración del repositorio.
