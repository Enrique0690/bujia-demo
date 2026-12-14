# Bujía

Una app para talleres mecánicos: cada carro del día, con su estado, en un solo tablero. El taller recibe el carro, anota lo que encuentra con su foto y su precio, y envía el presupuesto por un enlace. El cliente decide cada arreglo desde el celular, sin cuenta.

**[Probar la demo en vivo](https://bujia-taller.vercel.app)** · pulsa «Entrar como taller de prueba». No pide clave: te crea un taller propio con carros de ejemplo y se borra al día siguiente. No escribas datos reales.

![Tablero del taller](capturas/tablero-1440-light.png)

## Qué hace

- **Tablero del día:** los carros con su estado (por recibir, en revisión, esperan aprobación, en reparación, listos) y las próximas citas.
- **Orden con presupuesto:** cada hallazgo lleva urgencia, repuestos, mano de obra y foto.
- **Enlace para el cliente:** ve solo lo que se le envía y aprueba o rechaza arreglo por arreglo, desde el celular.
- **Citas sin cuenta:** el cliente agenda con la placa y la cambia o cancela con su código.
- **Historial por placa**, tema claro y oscuro, y uso completo con teclado.

| Tema oscuro | Enlace del cliente | Citas |
|---|---|---|
| ![Tablero en oscuro](capturas/tablero-1440-dark.png) | ![Enlace del cliente](capturas/enlace-390-light.png) | ![Cita](capturas/cita-390-light.png) |

## Cómo está hecha

Next.js (App Router) y TypeScript, Supabase (PostgreSQL con reglas de acceso por fila y autenticación) y Vercel. Cada visitante de la demo tiene su propia «sala» aislada por esas reglas, con un tope de 200 salas activas y un reinicio diario programado. Pruebas unitarias, de base de datos y de navegador (Playwright).

El código de la aplicación es privado. Los datos, nombres y placas de la demo son inventados.

## Licencia

Copyright (c) 2026 Enrique0690. Todos los derechos reservados: el código, el diseño y las capturas no se pueden copiar, modificar, distribuir ni usar sin permiso escrito del autor. Ver [LICENSE](LICENSE).
