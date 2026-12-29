# App de Sun Glow

App interna de Sun Glow para vender, llevar el inventario y anotar compras y costos. Hecha por NEXORA GROUP SOLUTION.

**Link:** https://sunglow-co.github.io/app/

## Qué hace

| Sección | Para qué sirve | Quién la ve |
| --- | --- | --- |
| Hoy | Lo que entró hoy, lo que falta despachar y cobrar, pedidos por atender y lo que hay que reponer. El administrador ve además la venta, la ganancia y la comisión del mes. | Todos |
| Nuevo pedido | Productos, datos de la clienta y pago (completo, abono o sin pagar). Descuenta el inventario al guardar. | Todos |
| Pedidos | Registrar pagos, marcar enviado o entregado, cancelar (devuelve las prendas al inventario). Buscar por nombre, celular o número. | Todos |
| Inventario | Unidades de cada producto. El administrador cambia precios, costos y fotos y agrega productos. | Todos |
| Compras | Lo que cuesta hacer cada producto, las compras anotadas, la comisión y el abono sugerido. | Administrador |
| Clientas | Lo que compró cada clienta. | Todos |
| Usuarios | Crear usuarios para quien vende, desactivarlos o hacerlos administradores. | Administrador |

## Primera vez

1. Abrir el link. Sale **Crear la cuenta de administrador**: nombre, usuario y clave. Esa primera cuenta queda como **Mantenimiento** (soporte NEXORA): tiene acceso total y el cliente no la ve ni la cambia.
2. Al entrar se cargan solos los 19 productos con sus fotos y precios: 7 sets Dual de 3 piezas (bikini y salida a escoger) a $215.000, 5 Ocaso en promoción a $96.000 (antes $120.000), 6 salidas que van en el set y el Bronzing Body Oil a $60.000.
3. En **Compras**, subir el archivo de la hoja de compras (`.json`) para cargar los costos y las compras. Ese archivo no está en este repositorio a propósito: el repositorio es público y los costos no.
4. En **Inventario**, poner los precios de venta que faltan y contar las unidades.
5. En **Usuarios**, crear el administrador del cliente y el usuario de cada persona que vende.

## Apartados, cambios y lotes

- **Plazo de los separados:** un pedido sin pago completo guarda las prendas durante el plazo que se pone en Compras (8 días si no se cambia). Al vencerse, Hoy avisa y el pedido sale de primero en Por atender, para cobrar o cancelar y liberar las prendas.
- **Cambios:** en un pedido pagado, enviado o entregado, **Hacer un cambio**: la clienta devuelve una prenda y se lleva otra (con su salida si es un set). El inventario se ajusta solo y la diferencia de precio queda anotada y suma o resta en lo vendido y la ganancia.
- **Body Oil por lotes:** en Inventario se agregan lotes con su fecha de vencimiento. Al vender se saca primero lo que vence antes y nunca lo vencido. Hoy avisa lo que vence en los próximos 60 días y lo vencido; un lote se saca escribiendo 0.

## Redes (solo el administrador)

- **Publicaciones:** "Armar el próximo mes" deja 12 publicaciones (martes una prenda, jueves Body Oil o un look, domingo estilo). La app arma la imagen (1080 × 1350) con la foto, el nombre y el precio de ese momento, y escribe el texto.
- Cada publicación se abre para editar el texto, el día y la hora, descargar la imagen, copiar el texto y el link para la historia, aprobarla y marcarla como programada.
- Se programa gratis en Meta Business Suite: Crear publicación, Instagram de Sun Glow, imagen y texto, Programar.
- **Links:** cada publicación trae su link a la tienda; también se crean links sueltos (por ejemplo, el de la biografía). Redes muestra cuántos pedidos y cuánta venta trajo cada link.

## Tienda en línea

- La tienda está en `tienda/` y se abre en https://sunglow-co.github.io/app/tienda/
- Los productos, precios, promociones y unidades salen en vivo de la app: lo que se cambia en **Inventario** se ve al instante en la tienda. Lo que no tiene precio no se muestra; las salidas sin precio aparecen como incluidas en el set Dual.
- La clienta arma su pedido (el set Dual con la salida que escoja), deja nombre, celular, ciudad y dirección, y el pedido llega a la app en **Pedidos › Llegaron de la página**. Ahí se pasa a pedido (se revisan unidades y precios y se descuenta el inventario) o se descarta.
- La tienda no ve costos, compras ni pedidos; solo puede dejar pedidos nuevos, con datos limitados.

## Mensualidad (NEXORA POS)

- La licencia de Sun Glow está en el Panel NEXORA, con el código `sunglow`. Ahí se registran los pagos, se cambia la mensualidad o se suspende.
- La app lee solo esa licencia (`licencias/sunglow` en el Firebase de NEXORA POS) y la sigue en vivo: 5 días antes del vencimiento el administrador ve un aviso, al vencerse todos ven un aviso rojo durante los días de gracia y después la app se bloquea hasta que se registre el pago. Al registrarlo se desbloquea sola.
- Con la app bloqueada solo entra Mantenimiento, con el botón **Entrar como soporte**. Los datos no se borran.
- En **Usuarios › Plan NEXORA** el administrador ve su plan y los planes con descuento; al elegir uno se abre WhatsApp con NEXORA.

## Datos técnicos

- Firebase: proyecto `sunglow-b3f0d` (Authentication con correo y clave, Firestore en `nam5`). La configuración web de Firebase es pública por diseño; lo que protege los datos son las reglas.
- Los usuarios entran con un nombre de usuario; por dentro se guarda como `usuario@usuarios.sunglow.app`.
- Las reglas de seguridad están en `firestore.rules` y se publican en Firebase › Firestore Database › Reglas.
- GitHub Pages publica la app con `.github/workflows/publicar.yml` cada vez que se sube un cambio a `main`.
- Si alguien olvida su clave: desactivar su usuario y crearle uno nuevo.
