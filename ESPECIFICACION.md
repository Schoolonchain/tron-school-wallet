# TRON SCHOOL WALLET: especificación funcional y técnica

## 1. Alcance
- Cartera móvil **sin custodia** para la red TRON.
- Plataforma: Android 11 (API 30) o superior. Objetivo: API 36.
- Arquitecturas: arm64 y x64.
- Tecnología: C# sobre .NET para Android, con interfaz propia y sin librerías de interfaz de terceros.
- Sin publicidad, sin analítica y sin servicios de Google.
- Redes: TRON principal, Shasta y Nile.
- Estado: beta, sin auditoría externa.

## 2. Gestión de las billeteras
- Creación con frase de 12 palabras, en español o en inglés. La versión en inglés es compatible con TronLink y otras carteras. La versión en español solo la leen las carteras de School On-Chain.
- Tras crear, verificación obligatoria de la copia en papel.
- Recuperación con las 12 palabras.
- Varias billeteras en el mismo dispositivo, cada una con su frase de 12 palabras, su llave en el chip, su nombre y su color.
  - No admite dos veces la misma frase.
  - No cambia de billetera mientras haya una operación sin confirmar o en espera de energía alquilada.
- Libreta de direcciones, una por billetera.
- Recepción con dirección completa, copia al portapapeles y QR con corrección de errores nivel H y logotipo central. La dirección se comprueba contra la llave.

## 3. Saldos y movimientos
- Saldo de TRX y tokens TRC-20, con valoración orientativa en USD.
- Historial en tres listas: transacciones, transferencias e internas. Cada operación se describe en lenguaje natural: swaps, autorizaciones, votos y préstamos.

## 4. Envíos
- Envío de TRX y de tokens TRC-20.
- Antes de firmar valida token, saldo y comisión, y simula el contrato.
- Firma solo lo que se ha revisado en pantalla.
- Bloquea envíos a contratos conocidos.
- En USDT comprueba el destino contra la lista de bloqueos de Tether y no deja firmar si está bloqueado.
- Sigue la operación hasta su confirmación. Si el resultado es desconocido, no la reenvía.
- Lector de QR por cámara propio. La cámara solo se activa en esa pantalla y no guarda imágenes.

## 5. Funciones de la red TRON
- Congelar, descongelar, delegar y reclamar energía y ancho de banda.
- Votar y cobrar la recompensa de los votos.
- Permisos de tokens: lista de autorizaciones concedidas, con el límite vigente leído en la red, y revocación.
- Vigilancia de los permisos de firma de la cuenta: compara con una lectura de referencia y marca en rojo los cambios.

## 6. Intercambio y finanzas descentralizadas
- **Swap** TRX↔tokens por los contratos de sun.io V1, V2, V3 y V4.
  - Cotiza todos los mercados, descarta los que no tienen liquidez y muestra el mejor descontada la comisión.
  - Permite fijar un margen y enseña el mínimo a recibir.
  - Retoma un swap interrumpido.
- **JustLend**: depositar, retirar, pedir prestado y pagar la deuda.
  - Ensaya cada operación antes de firmar.
  - Da por hecha la operación solo tras leer el recibo.
  - Muestra el uso de la garantía: aviso ámbar desde el 60 % y rojo desde el 80 % o si se puede liquidar.
- **Contratos**: catálogo de tokens y contratos con buscador.
  - Llamada a funciones con formularios explicados, ensayo sin firmar y revisión previa.
  - Modo manual avanzado.

## 7. Alquiler de energía
- Se ofrece cuando a un swap, un envío de tokens o una operación de JustLend le falta energía.
- Compara el coste de alquilar con el de quemar TRX.
- Consulta los proveedores marcados en Ajustes y ofrece el más barato.
- Si el más barato no publica cuánta energía le queda, lo advierte y permite intentarlo con él o pasar al siguiente más barato que sí lo publica.
- Un proveedor que cobra y no entrega la energía, y los de su mismo titular, no se usan durante 24 horas.
- Se firman dos operaciones con dos autenticaciones: el pago y la operación.
- La operación firmada se emite sola al llegar la energía. Antes se ensaya otra vez, y si ya no saldría bien, no se emite.
- Cancelable mientras espera.
- Si no se puede proteger lo firmado con el chip, no se paga el alquiler.
- Al terminar muestra el coste y el ahorro.

## 8. Seguridad
- **Llave de cifrado:** AES-256 en Android Keystore, en chip dedicado (StrongBox) o, si no hay, en la zona segura del procesador (TEE). Si el móvil solo permite guardarla por software, la cartera no opera.
- **Autenticación:** exige huella de clase fuerte en cada uso de la llave. No valen PIN ni patrón. Crear pide dos huellas y abrir o firmar, una.
- **Cambio de huellas:** si cambia el conjunto de huellas, el chip invalida las llaves de todas las billeteras y cada una se recupera con sus 12 palabras.
- **Clave de TRON:** se descifra en memoria solo para firmar y se borra a continuación.
- **Archivo de la billetera:** autenticado, de modo que cualquier alteración impide abrirlo. Solo se abre en ese dispositivo.
- **Frase de recuperación:**
  - Se introduce con un teclado propio, no con el del sistema.
  - Capturas, grabación y vista previa de recientes bloqueadas.
  - No se copia ni se pega.
- **Superposiciones:** ignora toques bajo ventanas superpuestas.
- **Copias:** copia de seguridad en la nube desactivada.
- **Red:**
  - Todas las conexiones de la cartera usan HTTPS.
  - Se exige comprobar la revocación de los certificados y se rechazan los inválidos.
- **Autocomprobación criptográfica en cada arranque.** Si falla, la cartera no abre.
- **Datos locales:**
  - La clave de TronGrid, las operaciones pendientes y lo firmado en espera se guardan cifrados con una llave aparte del chip.
  - El registro de actividad tiene tope de tamaño y de antigüedad, y no contiene claves ni palabras.

## 9. Datos de School On-Chain (47 herramientas en 6 temas)
Se leen de ficheros fijos y de solo lectura de la web de School On-Chain. Cada pantalla muestra la hora de lectura, y los datos se renuevan cada 6 horas. Encima va el bloque «Tu cuenta»: bloqueo de Tether sobre tu dirección, posición en JustLend, cuánto recibirías al vender y riesgo diario.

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
  - ¿Cuánto cuesta vender? TRON y otras 5 redes
  - Recuperar de JustLend: ¿puedo sacar mi dinero?
  - Recuperar de JustLend: mi cuenta
- **El mercado cripto (13)**
  - Precios, y miedo y codicia
  - Lectura del día
  - ¿Dónde está el capital?
  - Dinero depositado en aplicaciones, por cadena
  - Mapa de calor
  - Sectores: cuáles suben y cuáles bajan
  - Los veinte mayores sectores en 24 horas
  - Volatilidad: ¿mercado tranquilo o agitado?
  - Bitcoin y ether: volatilidad esperada frente a la real
  - Volatilidad, activo por activo
  - ¿Qué activos se desacoplan de bitcoin?
  - Quién se mueve con quién
  - Laboratorio de fundamentales
- **Riesgo y liquidez (6)**
  - Riesgo diario: ¿cuánto podría perder en un día?
  - Prueba de estrés: ¿y si el mercado se desploma?
  - Coste de salida: ¿cuánto recibiría si vendo?
  - Rango para un pool: ¿qué banda pongo?
  - Liquidez en Binance y Kraken
  - Liquidez: ¿hay más o menos dinero esperando que antes?

Los temas «Riesgo y liquidez» y «Tu cuenta» se calculan con lo que hay en la cartera, sin escribir nada.

## 10. Interfaz
- Navegación inferior: Inicio, Movimientos, Mercados, Contratos, Datos y Ajustes.
- Tema de color con 8 acentos. Los avisos de rojo, ámbar y verde no cambian.
- Idioma de la interfaz: español.

## 11. Permisos de Android
- `INTERNET`
- `USE_BIOMETRIC`
- `CAMERA`: solo en el lector de QR.
- `POST_NOTIFICATIONS`, `FOREGROUND_SERVICE` y `FOREGROUND_SERVICE_DATA_SYNC`: solo mientras espera la energía alquilada.
- `WAKE_LOCK`: solo mientras espera la energía alquilada.
- `HIDE_OVERLAY_WINDOWS`

## 12. Conexiones externas
- TronGrid (principal, Shasta y Nile) y TronScan, este último solo para lectura.
- Fichero de datos de School On-Chain, solo lectura.
- Páginas y API públicas de precios y disponibilidad de los proveedores de alquiler de energía.
- A los proveedores que trabajan por presupuesto se les pide el presupuesto, con la cantidad de energía y la duración. Después se les entrega la dirección que recibe la energía y el pago ya firmado, que emiten ellos. A los demás se les paga por la red.
- Ningún servicio recibe claves ni frases.

## 13. Limitaciones
- Solo red TRON.
- Sin custodia: si se pierden el móvil y las 12 palabras, no hay recuperación.
- Sin clave de TronGrid propia, la consulta de mercados tarda unos 3 minutos frente a unos 20 segundos con ella. Se configura en Ajustes.
- JustLend y la gestión de permisos de tokens solo están en la red real.
