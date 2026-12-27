# TRON SCHOOL WALLET: especificación funcional y técnica

## 1. Alcance
- Cartera móvil **sin custodia** para la red TRON.
- Plataforma: Android 11 (API 30) o superior. Objetivo: API 36.
- Arquitecturas: arm64, arm de 32 bits y x64.
- Tecnología: C# sobre .NET para Android, con interfaz propia y sin librerías de interfaz de terceros.
- Sin publicidad, sin analítica y sin servicios de Google.
- Redes: TRON principal, Shasta y Nile.
- Estado: beta, sin auditoría externa.

## 2. Gestión de las billeteras
- Creación con frase de 12 palabras, en español o en inglés. La versión en inglés es compatible con TronLink y otras carteras. La versión en español solo la leen las carteras de School On-Chain.
- Tras crear, verificación obligatoria de la copia en papel.
- Añadir una billetera que ya existe:
  - Con su frase: en inglés, de 12 a 24 palabras; en español, las 12 de las carteras de School On-Chain. La cartera busca las direcciones que salen de la frase, las muestra con su saldo y se eligen cuáles añadir.
  - Con su clave privada.
- Recuperación con las palabras o con la clave privada con que se creó o se añadió.
- Varias billeteras en el mismo dispositivo, cada una con su copia de seguridad (frase o clave privada), su llave en el chip, su nombre y su color.
  - No admite dos veces la misma dirección.
  - No cambia de billetera mientras haya una operación sin confirmar o en espera de energía alquilada.
- Libreta de direcciones, una por billetera.
- Recepción con dirección completa, copia al portapapeles y QR con corrección de errores nivel H y logotipo central. La dirección se comprueba contra la llave.

## 3. Saldos y movimientos
- Saldo de TRX y tokens TRC-20, con valoración orientativa en USD.
- En Inicio solo aparecen los tokens de la lista aprobada. Los desconocidos, los falsos y los TRC-10 se ven en Movimientos, con su aviso.
- Historial en tres listas: transacciones, transferencias e internas. Cada operación se describe en lenguaje natural: swaps, autorizaciones, votos y préstamos.

## 4. Envíos
- Envío de TRX y de tokens TRC-20. En la red real, solo de los tokens de la lista aprobada.
- Solo envía a direcciones de la libreta. Cada dirección se guarda con la huella y queda atada a esa billetera y a esa red.
- Antes de firmar valida token, saldo y comisión, y simula el contrato.
- Firma solo lo que se ha revisado en pantalla. Al poner la huella, firma y envía a la red en un solo paso.
- Bloquea envíos a contratos conocidos.
- En la revisión, el destino se compara también con la lista de hackeos de la web de School On-Chain.
- En USDT comprueba el destino contra la lista de bloqueos de Tether y no deja firmar si está bloqueado.
- Sigue la operación hasta su confirmación. Si el resultado es desconocido, no la reenvía.
- Lector de QR por cámara propio. La cámara solo se activa en esa pantalla y no guarda imágenes.
- **Envío de USDT y USDD sin gastar TRX en energía**, por un contrato de la red que pone toda la energía y cobra su comisión en el mismo token. Se activa con un interruptor en Inicio.
  - Es una llamada a ese contrato, emitida por TronGrid como cualquier otra operación: no hay ningún servidor del servicio en medio. De la cuenta solo gasta ancho de banda o, si el gratuito no llega, el TRX que lo paga.
  - La primera vez pide una autorización por moneda, sin límite, que sí gasta energía. Ese contrato solo mueve dinero de quien firma cada envío.
  - Su dueño puede cambiar la comisión. Por eso se lee antes de cada envío, y se muestra lo que llega, lo que sale de la cuenta y lo que costaría el envío normal.
  - Con ese contrato solo se firman dos operaciones: la autorización y el envío.
  - Si el contrato no tiene energía, la comisión ha cambiado o el ensayo no cuadra, se avisa y no se firma nada.

## 5. Funciones de la red TRON
- Congelar, descongelar, delegar y reclamar energía y ancho de banda.
- Votar y cobrar la recompensa de los votos.
- Permisos de tokens: lista de autorizaciones concedidas, con el límite vigente leído en la red, y revocación.
- Vigilancia de los permisos de firma de la cuenta: compara con una lectura de referencia y marca en rojo los cambios.
- Solo firma si la clave de la billetera basta sola en el permiso de dueño de la cuenta. Si no basta, o los permisos no se pueden leer, no prepara nada e Inicio lo avisa en rojo.
- **Prestar energía y ancho de banda a pedidos abiertos** de webs de alquiler:
  - Reúne sus pedidos y los ordena por lo que rinden con lo que la cuenta puede prestar.
  - Si la web lo pide, se reserva el pedido. Se presta con bloqueo desde los TRX congelados y la web paga, a la billetera o a su saldo en la web.
  - Lo que se firma para prestar es siempre un préstamo con bloqueo de ese recurso, a esa cuenta, por esa cantidad y ese tiempo. Para entrar en alguna web se firma además un mensaje (ver «Conexiones externas»). No se crea ningún pedido.

## 6. Intercambio y finanzas descentralizadas
- **Swap** entre TRX y tokens, y de un token a otro, por los contratos de sun.io V1, V2, V3 y V4.
  - Cotiza los mercados de una lista cerrada (los de sun.io cuyos dos tokens están aprobados), por el enrutador de sun.io y por la vía directa, descarta los que no tienen liquidez y elige el que más deja descontada la comisión.
  - Si alquilar la energía sale más barato que quemar TRX, la comisión se cuenta alquilando, y también se muestra la de quemar.
  - Avisa si el cambio pierde más de un 3 % del valor.
  - Permite fijar un margen y enseña el mínimo a recibir.
  - Retoma un swap interrumpido.
- **BRST**: acuñar con TRX, pedir la devolución y reclamar los TRX cuando vence el plazo, con el contrato que lo emite y no con un mercado.
  - La autorización para la devolución es solo por esa cantidad.
  - Ensaya cada operación antes de firmar y da por hecha la operación solo tras leer el recibo.
- **JustLend**: depositar, retirar, pedir prestado y pagar la deuda.
  - Ensaya cada operación antes de firmar.
  - Da por hecha la operación solo tras leer el recibo.
  - Muestra el uso de la garantía: aviso ámbar desde el 60 % y rojo desde el 80 % o si se puede liquidar.
- **Contratos**: catálogo de tokens y contratos con buscador, y lectura de cualquier otro contrato por su dirección.
  - Llamada a funciones con formularios explicados, ensayo sin firmar y revisión previa.
  - Modo manual avanzado.

## 7. Alquiler de energía
- Se ofrece cuando a un swap, un envío de tokens o una operación de JustLend le falta energía.
- Compara el coste de alquilar con el de quemar TRX.
- Consulta los proveedores marcados en Ajustes y ofrece el más barato.
- Mercados lo tiene en cuenta al comparar los swaps.
- Si el más barato no publica cuánta energía le queda, lo advierte y permite intentarlo con él o pasar al siguiente más barato que sí lo publica.
- Un proveedor que cobra y no entrega la energía, y los de su mismo titular, no se usan durante 24 horas.
- Se firman dos operaciones con dos autenticaciones: el pago y la operación.
- La operación firmada se emite sola al llegar la energía. Antes se ensaya otra vez, y si ya no saldría bien, no se emite.
- Cancelable mientras espera.
- Si no se puede proteger lo firmado con el chip, no se paga el alquiler.
- Al terminar muestra el coste y el ahorro.
- En el alquiler automático se paga solo a la dirección de pago del proveedor que figura en la cartera y por el importe exacto de la oferta.
- **Alquiler a medida**, en Ajustes: se escribe cuánta energía y se elige cuánto tiempo, de minutos a 30 días. La lista de proveedores se ordena del más barato al más caro.
  - De cada proveedor se mira lo que dura al menos ese tiempo y da al menos esa energía. Si algo más largo o con más energía sale más barato, se ofrece eso.
  - Se alquila al más barato de los marcados, con un solo pago firmado.
  - Si un proveedor da una dirección de pago distinta en cada pedido, se avisa en ámbar de que no se puede comparar con ninguna lista.
  - Si un proveedor arma el pago, la cartera lo comprueba entero antes de mostrarlo.

## 8. Seguridad
- **Llave de cifrado:** AES-256 en Android Keystore, en chip dedicado (StrongBox) o, si no hay, en la zona segura del procesador (TEE). Si el móvil solo permite guardarla por software, la cartera no opera.
- **Autenticación:** exige biometría de clase fuerte en cada uso de la llave: la huella o, en los móviles que lo tengan, un reconocimiento facial de esa clase. No valen PIN ni patrón. Crear pide dos autenticaciones y abrir o firmar, una.
- **Cambio de huellas:** si se añade una huella al móvil o se quitan todas, el chip invalida las llaves de todas las billeteras y cada una se recupera con su copia de seguridad (sus palabras o su clave privada).
- **Clave de TRON:** se descifra en memoria, con la huella, solo para lo que la necesita (firmar, comprobar la dirección de recepción o la copia en papel, o mostrarla) y se borra a continuación.
- **Archivo de la billetera:** autenticado, de modo que cualquier alteración impide abrirlo. Solo se abre en ese dispositivo.
- **Frase de recuperación y clave privada:**
  - Se introducen con un teclado propio, no con el del sistema.
  - Capturas, grabación y vista previa de recientes bloqueadas.
  - Se pueden ver para apuntarlas en papel, con la huella, y se borran de la pantalla al poco tiempo.
  - No se copian. La frase tampoco se pega. La clave privada se puede pegar al añadirla o recuperarla, y la cartera la quita al momento de lo copiado.
- **Superposiciones:** ignora toques bajo ventanas superpuestas.
- **Copias:** desactivadas la copia de seguridad en la nube y el paso de los datos a un móvil nuevo.
- **Red:**
  - Las conexiones de la cartera usan HTTPS. Solo va sin cifrar la consulta a las autoridades de certificación de si un certificado está anulado.
  - Se exige comprobar la revocación de los certificados y se rechazan los inválidos.
- **Autocomprobación criptográfica en cada arranque.** Si falla, la cartera no abre.
- **Datos locales:**
  - Las claves de TronGrid y de TronScan y las operaciones pendientes se guardan cifradas con una llave aparte del chip.
  - Lo firmado en espera de energía se cifra con esa misma llave y solo está en la memoria: nunca se escribe en el móvil.
  - El registro de actividad tiene tope de tamaño y de antigüedad, y no contiene claves ni palabras.

## 9. Datos de School On-Chain (47 herramientas en 6 temas)
Se leen de ficheros fijos y de solo lectura de la web de School On-Chain; lo de la propia cuenta y «Comprobar una dirección» se leen de la red TRON. Cada pantalla muestra la hora de lectura, y los datos se renuevan cada 6 horas. Encima va el bloque «Tu cuenta»: bloqueo de Tether sobre tu dirección, posición en JustLend, cuánto recibirías al vender y riesgo diario.

- **Stablecoins y Tether (5)**
  - Comprobar una dirección
  - Bloqueos de USDT por día
  - Últimos bloqueos de USDT, uno a uno
  - Paridad: ¿sigue valiendo 1 dólar?
  - Stablecoins por cadena
- **USDT0 (6)**
  - USDT0 de un vistazo
  - USDT0 en circulación, red a red
  - Direcciones bloqueadas, por red
  - Direcciones bloqueadas, una a una
  - Rutas por las que se mueve más dinero
  - Traspasos que siguen en camino
- **TRX (14)**
  - TRX que quedan libres cada día
  - Calendario de descongelaciones, cuenta a cuenta
  - TRX ya libres que nadie ha retirado
  - Mayores descongelaciones de los próximos 14 días
  - Descongelaciones de una dirección concreta
  - Reparto del TRX de un vistazo
  - ¿De quién es el TRX?
  - Mayores cuentas de TRX sin nombre conocido
  - Cuentas sin nombre, por tamaño
  - Las 100 mayores cuentas de TRON
  - Quema y emisión de TRX de un vistazo
  - Quema y emisión por trimestre (gráfico)
  - Quema y emisión por trimestre (tabla)
  - Quema y emisión por año
- **sun.io y JustLend (3)**
  - ¿Cuánto cuesta vender en sun.io?
  - Recuperar de JustLend: ¿puedo sacar mi dinero?
  - Recuperar de JustLend: mi cuenta
- **El mercado cripto (13)**
  - Lectura del día
  - Precios, y miedo y codicia
  - ¿Dónde está el capital?
  - Stablecoins por cadena
  - Dinero depositado en aplicaciones, por cadena
  - Mapa de calor
  - Sectores por plazo
  - Veinte sectores en 24 horas
  - Volatilidad: ¿tranquilo o agitado?
  - Volatilidad esperada frente a la real
  - Desacoples
  - Quién se mueve con quién
  - Laboratorio de fundamentales
- **Riesgo y liquidez (6)**
  - Riesgo diario: ¿cuánto podría perder en un día?
  - Prueba de estrés: ¿y si el mercado se desploma?
  - Coste de salida: ¿cuánto recibiría si vendo?
  - Rango para un pool: ¿qué banda pongo?
  - Liquidez en Binance y Kraken
  - Liquidez: ¿hay más o menos dinero esperando que antes?

El riesgo diario, la prueba de estrés, el coste de salida y el bloque «Tu cuenta» se calculan con lo que hay en la cartera, sin escribir nada.

## 10. Interfaz
- Navegación inferior: Inicio, Movimientos, Mercados, Contratos, Datos y Ajustes.
- Tema de color con 8 acentos. Los avisos de rojo, ámbar y verde no cambian.
- Idiomas de la interfaz: español, inglés y ruso. No se traducen las palabras de recuperación, las direcciones ni los nombres de los tokens y las billeteras.

## 11. Permisos de Android
- `INTERNET`
- `USE_BIOMETRIC`
- `CAMERA`: solo en el lector de QR.
- `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE` y `FOREGROUND_SERVICE_DATA_SYNC`: solo mientras espera la energía alquilada.
- `WAKE_LOCK`: solo mientras espera la energía alquilada.
- `HIDE_OVERLAY_WINDOWS`

## 12. Conexiones externas
- TronGrid (principal, Shasta y Nile) y TronScan, este último solo para lectura y, si se pone en Ajustes, con una clave propia.
- Fichero de datos de School On-Chain, solo lectura.
- Páginas y API públicas de precios y disponibilidad de los proveedores de alquiler de energía.
- A los proveedores que trabajan por presupuesto se les pide el presupuesto, con la cantidad de energía y la duración. Después se les entrega la dirección que recibe la energía y el pago ya firmado, que emiten ellos. A los demás se les paga por la red.
- En el alquiler a medida, a algunos proveedores se les hace antes de pagar un pedido con la dirección que recibe la energía, y a otros se les entrega el pago ya firmado, que emiten ellos.
- Webs con pedidos abiertos de energía y ancho de banda, por sus páginas fijas: se leen los pedidos, se reserva, se avisa del préstamo y se pide el cobro.
  - A algunas se les entrega el préstamo ya firmado y lo emiten ellas. Si una lo arma, la cartera solo lo firma si es exactamente el préstamo revisado.
  - Una pide entrar firmando un mensaje, que se muestra entero. Su sesión solo está en la memoria y solo se envía a esa web.
- Ningún servicio recibe claves privadas ni frases. Las claves de acceso de TronGrid y de TronScan solo se envían a su servicio.

## 13. Limitaciones
- Solo red TRON.
- Sin custodia: si se pierden el móvil y la copia de seguridad (las palabras o la clave privada), no hay recuperación.
- Sin clave de TronGrid propia, la consulta de mercados tarda minutos; con ella, unos segundos. Se configura en Ajustes.
- Los swaps, JustLend, la gestión de permisos de tokens, el alquiler de energía, el envío de USDT y USDD sin TRX, BRST y el préstamo a pedidos abiertos solo están en la red real.
