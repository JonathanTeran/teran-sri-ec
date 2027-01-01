# Changelog

All notable changes to `teran-sri-ec` will be documented in this file.

## [Sin publicar]

### Fixed — contraseña incorrecta del .p12 que a veces salía como error de PHP

- `CertificateLoader::loadViaOpensslCli()`: si el binario `openssl` termina sin leer la contraseña (OpenSSL 1.1 ante `-legacy`), `fwrite()` avisaba «Broken pipe» y, en frameworks que convierten los avisos en excepciones (Laravel), se perdía la `CertificateException`. Ahora decide el código de salida del proceso.

## [2.4.2] - 2026-10-13

### Fixed — razón social y direcciones con paréntesis rechazadas por el XSD local

- `factura_v2.1.0.xsd` declaraba `[^(\r?\n)]*` para `razonSocial`, `nombreComercial` y `direccion`. Dentro de una clase de caracteres los paréntesis y el `?` son literales, así que la validación local rechazaba cualquier texto con `(`, `)` o `?` antes de enviarlo: «HAID (ECUADOR) FEED CIA. LTDA.» (factura real bloqueada el 2026-10-13), direcciones como «Av. Quito (frente al parque)». Ahora es `[^\n]*`, el patrón del XSD oficial del SRI (el mismo que ya usa `liquidacionCompra_v1.1.0.xsd`). Afecta a `razonSocial`, `nombreComercial`, `dirMatriz`, `dirEstablecimiento`, `razonSocialComprador` y `direccionComprador`.

### Calidad
- `tests/Unit/Schema/TextoLibreXsdTest.php`: los seis campos aceptan paréntesis y `?`, y siguen rechazando el salto de línea.

## [2.4.1] - 2026-10-04

### Changed — fallas de comunicación con el SRI en español

- `CommunicationException` ya no repite el texto crudo de `SoapClient`/libxml/cURL ("Could not connect to host", "Error Fetching http headers", "failed to load external entity"…). El nuevo `Support\MensajeSri` lo traduce a una frase que dice qué pasó con el SRI (sin conexión, sin respuesta a tiempo, WSDL inaccesible, DNS, SSL, 502/503/504, página de mantenimiento en vez de XML) y conserva el texto original sólo cuando no lo reconoce. Formato: `Error de comunicación con el SRI tras N intentos: <explicación>.`
- La excepción encadena el `SoapFault` original como `previous`, así el texto crudo sigue disponible para diagnosticar.
- Aplica a los dos transportes: `Transport\SoapClientTransport` (API 2.x) y `Soap\SriSoapClient` (API 1.x).

## [2.4.0] - 2026-09-25

### Added — factura de reembolso de gastos (codDocReembolso 41)

- `FacturaGenerator` (API 1.x) serializa el bloque de reembolso: en `infoFactura` los totales `codDocReembolso`, `totalComprobantesReembolso`, `totalBaseImponibleReembolso` y `totalImpuestoReembolso` (entre `totalDescuento` y `totalConImpuestos`, como exige el XSD), y el elemento `<reembolsos>` con un `<reembolsoDetalle>` por comprobante reembolsado (`tipoIdentificacionProveedorReembolso`, `identificacionProveedorReembolso`, `codPaisPagoProveedorReembolso`, `tipoProveedorReembolso`, `codDocReembolso`, `estabDocReembolso`, `ptoEmiDocReembolso`, `secuencialDocReembolso`, `fechaEmisionDocReembolso`, `numeroautorizacionDocReemb` y `detalleImpuestos`). Antes esas claves se descartaban en silencio y la factura salía como venta ordinaria.
- Ojo con el nombre oficial del elemento del número de autorización: `numeroautorizacionDocReemb` (así, truncado, en el XSD del SRI).

### Calidad
- `tests/Unit/Generators/FacturaGeneratorReembolsoTest.php`: la factura con reembolsos valida contra `factura_v2.1.0.xsd`, el orden de los totales es el del XSD y una factura sin reembolsos no cambia.

## [2.3.2] - 2026-09-23

### Fixed — el motivo real de una devolución en recepción se perdía

- Cuando el SRI devolvía el comprobante en recepción (`DEVUELTA`), la `ValidationException` llevaba solo el título de cada mensaje y descartaba `informacionAdicional`, que es donde el SRI dice el motivo concreto. Caso real: «ARCHIVO NO CUMPLE ESTRUCTURA XML» cuyo detalle era «No existe un contribuyente registrado con el RUC …» — quien emitía buscaba un error de estructura que no existía.
- Nuevo `Dto\Mensaje::texto()`: el mensaje con su información adicional (`mensaje: detalle`), sin repetirla si ya está en el mensaje. `SRI::procesar()` lo usa para los errores de la devolución. Los consumidores que buscan un texto dentro del error (p. ej. «CLAVE ACCESO REGISTRADA») siguen funcionando.

### Calidad
- 3 tests nuevos (`tests/Unit/Dto/MensajeTest.php`).

## [2.3.1] - 2026-09-23

### Fixed — `contribuyenteRimpe` en el XSD de factura: solo las dos leyendas oficiales

- **`resources/xsd/factura_v2.1.0.xsd` declaraba `contribuyenteRimpe` como `maxLength 40`**, distinto del XSD oficial del SRI, que admite solo dos valores exactos: `CONTRIBUYENTE RÉGIMEN RIMPE` y `CONTRIBUYENTE NEGOCIO POPULAR - RÉGIMEN RIMPE` (guion corto). Dos efectos:
  - **Toda factura de un negocio popular fallaba la validación local** (`[facet 'maxLength'] The value has a length of '45'`) aunque fuera correcta, y no llegaba a enviarse.
  - **Las leyendas inventadas que caben en 40 caracteres pasaban** (p. ej. `CONTRIBUYENTE RÉGIMEN RIMPE EMPRENDEDOR`) y el SRI las devolvía con «ARCHIVO NO CUMPLE ESTRUCTURA XML».
- Ahora el tipo es una enumeración con esas dos leyendas: la validación local acepta lo mismo que el SRI y el error nombra los valores válidos. El XSD de liquidación de compra ya las restringía con el patrón oficial; sin cambios.

### Changed
- `Dto\AutorizacionResponse::fromSoap()` desenvuelve `RespuestaAutorizacionComprobante` solo si es un objeto. Mismo comportamiento con respuestas reales del SRI; deja PHPStan (nivel máximo) sin errores, que tenía el CI en rojo desde 2.2.1.

### Calidad
- 14 tests nuevos (`tests/Unit/Schema/ContribuyenteRimpeXsdTest.php`): factura y liquidación generadas con cada leyenda oficial validan contra su XSD; cinco leyendas inventadas (sufijo «EMPRENDEDOR», guion largo, sin tilde, minúsculas, espacio al final) se rechazan en `contribuyenteRimpe`.

## [2.3.0] - 2026-09-16

### Added — RUC del proveedor del sistema en la información adicional (Resolución NAC-DGERCGC26-00000027)

- **Normativa:** la Resolución NAC-DGERCGC26-00000027 (R.O. 5.º Supl. 335, 28-jul-2026) y la **Ficha Técnica de Comprobantes Electrónicos Offline v2.34, Anexo 26** obligan a quien emite con un sistema de un tercero a incluir en todos sus comprobantes `<campoAdicional nombre="RUC Proveedor">RUC</campoAdicional>`. Plazo: 60 días calendario desde la publicación (**26-sep-2026**).
- **Nueva clase `Teran\Sri\InfoAdicional`**: normaliza la información adicional (mapa o lista de pares), descarta valores vacíos, valida el máximo de 15 campos y 300 caracteres del XSD, valida el RUC del proveedor (13 dígitos terminados en 001) y lo agrega al final con el nombre exacto, sin duplicarlo.
- **API 1.x:** `SRI::setRucProveedor(?string)` lo aplica a todos los comprobantes de la instancia; también se acepta la llave `rucProveedor` en el array de cada comprobante. Los seis generadores lo escriben.
- **API 2.0:** los seis documentos (`Factura`, `NotaCredito`, `NotaDebito`, `GuiaRemision`, `Retencion`, `LiquidacionCompra`) aceptan ahora `infoAdicional` (y `rucProveedor` en `fromArray()`). **Antes los serializadores 2.0 no escribían `<infoAdicional>` en ningún comprobante**, así que no había forma de cumplir la norma con esta API. `SriClient::create(..., rucProveedor:)` lo aplica a lo que emita; los serializadores aceptan `$rucProveedor` como tercer argumento.
- Compatible hacia atrás: sin `rucProveedor` ni `infoAdicional`, la salida no cambia.

### Changed
- `XmlGenerator::addInfoAdicional()` descarta campos con valor vacío (el XSD exige al menos un carácter) y lanza `ValidationException` con más de 15 campos, en vez de producir un XML que el SRI rechaza por estructura.

### Calidad
- 19 tests nuevos (`tests/Unit/InfoAdicionalTest.php`, `tests/Unit/RucProveedorComprobantesTest.php`): paridad 1.x ↔ 2.0 con el campo en NC, ND, guía y retención; validación contra el XSD oficial de factura y liquidación; inyección desde `SRI` y desde `SriClient` en el XML firmado enviado.

## [2.2.2] - 2026-07-07

### Changed — Descripción de firma XAdES sin marca de terceros

- **`Signature\XadesSignature` (API 1.x) tenía hardcodeado** el texto `DOCUMENTO EMITIDO CON ECUAFACT ... ecuanexus.com` en el `etsi:Description` del `DataObjectFormat` de la firma. Ese texto (marca de un tercero) aparecía en el XML firmado de todos los comprobantes. Es texto libre sin valor fiscal para el SRI.
- Ahora la descripción es **configurable** vía constructor: `new XadesSignature($p12, $pass, $descripcion)`, y en la API 1.x vía `SRI::setDescripcionFirma(?string)`. Si no se define, usa `XadesSignature::DEFAULT_DESCRIPTION` (`"Comprobante electrónico SRI Ecuador"`, neutral, sin terceros).
- El firmador 2.0 (`Signing\XadesSigner`) ya era configurable — sin cambios.

### Calidad
- 3 tests de regresión (`tests/Unit/Signature/XadesSignatureDescriptionTest.php`): sin marca de terceros, descripción personalizada y default ante descripción vacía.

## [2.2.1] - 2026-07-07

### Fixed — Autorización reportada como 'ERROR' pese a estar AUTORIZADA (crítico)

- **`Dto\AutorizacionResponse::fromSoap()` no desenvolvía el nodo raíz `RespuestaAutorizacionComprobante`.** El SRI envuelve la respuesta de autorización en ese nodo (igual que recepción en `RespuestaRecepcionComprobante`, que sí se desenvolvía). Al leer `$data->autorizaciones->autorizacion` un nivel demasiado arriba, **nunca** se encontraba la autorización y **todo comprobante AUTORIZADO se reportaba como `estado = 'ERROR'`** (sin número de autorización). Corregido con `$root = $data->RespuestaAutorizacionComprobante ?? $data;`, manteniendo compatibilidad con respuestas sin wrapper.
- Afecta a `SRI::consultarAutorizacion()` y al flujo `*FromArray()` (API 1.x).

### Calidad
- 3 tests de regresión (`tests/Unit/Dto/AutorizacionResponseTest.php`): con wrapper, sin wrapper y sin nodo de autorización.

## [2.2.0] - 2026-07-01

### Added — Liquidación de Compra de Bienes y Prestación de Servicios (codDoc `03`)

- **Nuevo documento soportado en ambas APIs**, espejando la implementación de Factura:
  - **API 2.0:** DTO inmutable `Teran\Sri\Documents\LiquidacionCompra` (con `::fromArray()` y validación en construcción — proveedor 04–08, fecha `dd/mm/aaaa`, detalles/pagos no vacíos) + `Teran\Sri\Xml\LiquidacionCompraXmlSerializer` (raíz `<liquidacionCompra id="comprobante" version="1.1.0">`).
  - **API 1.x:** `SRI::liquidacionCompraFromArray(array $data)` (mismo patrón que `facturaFromArray`, llave `infoLiquidacionCompra`) + `Generators\LiquidacionCompraGenerator`.
  - Constantes/catálogos: `SRI::TIPO_LIQUIDACION_COMPRA = '03'`, `TipoComprobante::LiquidacionCompra`, y registro en el mapa XSD de `SRI::validarXml()`.
- **XSD oficial** `resources/xsd/liquidacionCompra_v1.1.0.xsd` (LiquidacionCompra_V1.1.0 de la Ficha Técnica del SRI, esquema offline), con la misma adaptación que el de factura: la firma `ds:Signature` se acepta vía `xsd:any processContents="lax"` en lugar de importar `xmldsig-core-schema.xsd`, para validar el XML antes y después de firmar sin archivos extra. Tanto el generador 1.x como el serializador 2.0 se validan contra este XSD en tests, incluido el flujo completo de firma XAdES-BES (firma verificada criptográficamente).

### Added — Factura de exportación (comercio exterior)

- `FacturaGenerator` (API 1.x) soporta el bloque de comercio exterior en `infoFactura`, en el orden estricto del XSD: `comercioExterior`, `incoTermFactura`, `lugarIncoTerm`, `paisOrigen`, `puertoEmbarque`, `puertoDestino`, `paisDestino`, `paisAdquisicion`, `incoTermTotalSinImpuestos`, y los costos internacionales `fleteInternacional`, `seguroInternacional`, `gastosAduaneros`, `gastosTransporteOtros`. Sin datos de exportación la salida es idéntica a la anterior.

### Calidad
- 15 tests nuevos de liquidación (documento, generador y serializador validados contra el XSD) · PHPStan nivel máximo sin errores nuevos.

## [2.1.0] - 2026-06-11

Minor retrocompatible: el rechazo de emisión ahora distingue la **etapa**.

### Added
- **`EmissionResult::$rejectedStage`** (`?RejectionStage`, default `null`): cuando
  `status === EmissionStatus::Rejected`, expone si el rechazo fue en **recepción**
  (`RejectionStage::Recepcion` — comprobante DEVUELTO, nunca entró al SRI; se puede
  corregir y re-emitir con la misma clave) o en **autorización**
  (`RejectionStage::Autorizacion` — NO AUTORIZADO, quedó registrado). v2.0 colapsaba
  ambos en `Rejected` y los consumidores que necesitan el routing legal
  DEVUELTO/NO_AUTORIZADO (p. ej. facturación con reintentos) perdían la distinción.
- Nueva enum `Teran\Sri\Emission\RejectionStage` (`Recepcion` | `Autorizacion`).

### Notas de compatibilidad
- 100% retrocompatible: parámetro nuevo opcional al final del constructor de
  `EmissionResult`; `EmissionStatus` no cambia (sin casos nuevos — los `match`
  exhaustivos existentes siguen compilando). Consumidores que no lean
  `rejectedStage` no notan ningún cambio.
## [2.0.3] - 2026-06-05

Patch **crítico de correctitud de la firma** (+ autorización, rendimiento y ejemplos). Retrocompatible.

### Fixed — Firma XAdES (crítico para certificados Uanataca / eIDAS)
- **El `<ds:X509IssuerName>` ahora coincide exactamente con `javax.security.auth.x500.X500Principal.getName("RFC2253")`**, que es lo que valida el stack Java del SRI. Antes, los atributos del emisor sin palabra clave estándar — en particular `organizationIdentifier` (OID **2.5.4.97**), presente en certificados **Uanataca** y eIDAS — se emitían en formato OpenSSL (`organizationIdentifier=VATES-…`), lo que provocaba el rechazo **`[39] FIRMA INVALIDA – La información sobre el certificado de firma no se ajusta a XAdES`** al autorizar. Ahora se emiten como `2.5.4.97=#0c0f…` (OID numérico + valor en DER hexadecimal), idéntico a Java. Verificado **byte-a-byte contra OpenJDK 17** con certificados reales y de prueba, incluido el escaping completo (`, + " \ < > ; = #`). Nueva clase `Teran\Sri\Signing\IssuerName` (parser DER dedicado, con tests y revisión adversarial). **Aplica al API 2.0 (`XadesSigner`) y al API 1.x (`XadesSignature`).**
- **Sin regresión:** para certificados de CAs con solo atributos estándar (CN/O/OU/C/L/ST — el caso de las CAs ecuatorianas comunes), la salida del IssuerName es **idéntica** a la anterior. Los usuarios actuales no notan ningún cambio.

### Fixed — Autorización
- La consulta de autorización inmediatamente posterior a `RECIBIDA` (cuando el SRI todavía no ha generado el nodo `<autorizacion>`) ahora se interpreta como **`EN PROCESO`** (reintentable), no como `NO AUTORIZADO` (rechazo terminal). Afecta a `SoapResponseParser` y `SoapStdClassParser`.

### Performance
- **Firma ~22% más rápida**: `XadesSigner` ahora también memoiza la **clave privada parseada** (`openssl_pkey_get_private`), además del parseo del certificado introducido en 2.0.1. Reutiliza la misma instancia de `XadesSigner` para aprovechar la caché.

### Docs / Ejemplos
- Nuevo `examples/smoke-prueba-sri.php`: prueba el flujo completo (firmar → enviar → autorizar) contra el ambiente de **pruebas** del SRI con tu propio certificado. La clave del `.p12` se pide por consola (nunca por `argv`); el certificado nunca sale de tu máquina.

### Calidad
- 171 tests · PHPStan nivel máximo limpio · la nueva clase `IssuerName` pasó revisión adversarial de seguridad (parser DER robusto ante certificados malformados: sin lecturas fuera de límites ni bucles).

## [2.0.2] - 2026-06-04

### Docs
- Botón **"Invítame un café"** (PayPal) en el README, en `composer.json` (`funding`) y en `.github/FUNDING.yml` (botón *Sponsor* de GitHub).
- Corregido el badge de versión de PHP en el README (8.1 → 8.2, acorde al mínimo real del 2.0).

## [2.0.1] - 2026-06-04

Patch de **rendimiento**, retrocompatible. Misma salida (firma idéntica y verificada).

### Performance
- **Firma ~12% más rápida** (de ~520 a ~580 comprobantes/seg en el pipeline completo): `XadesSigner` ahora **memoiza el parseo del certificado** (`openssl_x509_parse`, detalles de la clave, DN, serial, digest), que no cambia entre documentos. Comportamiento idéntico — los tests de verificación criptográfica, golden y determinismo siguen verdes. **Sugerencia para lotes:** reutiliza la misma instancia de `XadesSigner` (y del serializador) en vez de crear una nueva por documento, para aprovechar la caché. Para mayor throughput, la firma es *stateless* y escala con workers en paralelo.

## [2.0.0] - 2026-06-04

Rediseño mayor: **núcleo agnóstico de framework, tipado, seguro, con envío masivo.** El API 1.x (`SRI`) se mantiene **intacta y funcional** (deprecada) — el código existente sigue corriendo; solo se sube el constraint `^1.0` → `^2.0`.

### Added — API 2.0 (recomendada)
- **Modelo de documentos tipado:** DTOs inmutables `Factura`, `NotaCredito`, `NotaDebito`, `GuiaRemision`, `Retencion` (+ sub-objetos), con `::fromArray()` (mismas llaves de 1.x) y validación en construcción. Dinero decimal-seguro (`Money`, bcmath). Catálogos como enums (`Ambiente`, `TipoComprobante`, `FormaPago`, …).
- **Serializadores XML** para los 5 comprobantes, verificados por **paridad** contra los generadores 1.x probados en producción + escape correcto. La factura declara `version="2.1.0"` (corrige el `1.1.0` del path 1.x).
- **Carga de certificado endurecida** (`CertificateLoader`): contraseña por `stdin` (no por `argv`) y clave privada descifrada **nunca escrita a disco** (capturada por stdout) en el *fallback* de OpenSSL CLI.
- **Firma XAdES-BES** (`XadesSigner`): port fiel del 1.x, `Clock` inyectable (firma determinista y testeable), descripción configurable (sin branding de terceros), **verificada criptográficamente**.
- **`SriClient::emit()`** orquesta serializar → firmar → enviar → autorizar, devolviendo un `EmissionResult` inmutable (con `ArrayAccess` para compat 1.x: `$r['claveAcceso']`, `$r['xmlFirmado']`).
- **Transportes intercambiables** (`SriTransportInterface`): `SoapClientTransport` (ext-soap, funciona out-of-the-box) y `Psr18SoapTransport` (cualquier cliente PSR-18).
- **Envío masivo** (`BatchEmitter` / `BatchProcessor`): máquina de estados por documento, **idempotente** (clave de acceso), reintentos con backoff, rate-limit (interfaz), repositorio (interfaz + implementación in-memory). Reanudable.

### Changed
- **PHP mínimo: 8.2** (antes 8.1, ya fuera de soporte de seguridad).
- Nuevas dependencias: `ext-bcmath`, `psr/http-client`, `psr/http-factory` (solo interfaces; el cliente HTTP concreto lo inyecta el usuario para el transporte PSR-18).
- El API `SRI` (1.x, basada en arrays) queda **`@deprecated`** en favor de `SriClient` / `BatchEmitter`. Se eliminará en 3.0.

### Security
- Remediados los hallazgos de auditoría **M-1** (password del `.p12` en línea de comandos) y **M-2** (clave privada a disco) en el nuevo camino de carga. Firma cripto-verificada. **PHPStan nivel máximo sin errores** en el código 2.0 (capturó bugs reales de null-safety).

### Calidad
- 165 tests · CI con GitHub Actions (PHP 8.2/8.3/8.4) · PHPStan nivel máximo · cada incremento revisado por agentes independientes (spec + calidad + seguridad).

### ⚠️ Antes de usar en producción
- Hacer un **smoke test** de un transporte contra el ambiente de **pruebas** del SRI (`celcer.sri.gob.ec`) con un comprobante firmado real: el formato SOAP está verificado contra la documentación, no contra el servicio en vivo.

### Migración
- El código 1.x **sigue funcionando sin cambios**. Para adoptar el API nuevo: `$sri->facturaFromArray($a)` → `$client->emit(Factura::fromArray($a), $clave)`. Ver la sección "API 2.0" del README.

## [1.1.2] - 2026-06-04

Endurecimiento de seguridad adicional (hardening), 100% retrocompatible. No cambia la salida de los comprobantes.

### Security
- **Limpieza garantizada del temporal del certificado:** el `.p12` y el PEM con la clave privada descifrada del *fallback* de OpenSSL CLI ahora se borran en un bloque `finally`, en cualquier salida (éxito, error o excepción). Antes, ciertos caminos de error podían dejar la clave en el directorio temporal.
- **Validación de nombres XML:** un nombre de campo inválido (p. ej. una clave con espacios en `infoAdicional` o en los impuestos) ahora lanza `ValidationException` capturable en vez de un `DOMException` fatal no controlado.
- **Dist más limpio:** `.gitattributes` (`export-ignore`) excluye del paquete distribuido las utilidades de desarrollo (`verify_p12.php`, `example.php`), los tests, la config de PHPUnit y `vendor/`. Menos superficie y tamaño, sin afectar instalaciones existentes.

### Pendiente para 2.0
- Pasar la contraseña del `.p12` por `stdin` (no por `argv`) y mantener la clave privada fuera de disco en el *fallback* de OpenSSL CLI (hallazgos M-1/M-2 de la auditoría; solo afectan a hosting compartido con certificados legacy). Requiere un certificado legacy de prueba para validarlo sin riesgo.

## [1.1.1] - 2026-06-04

Parche de **seguridad**, 100% retrocompatible. No cambia la salida de los comprobantes.

### Security
- **Fuga de datos sensibles (alta):** se eliminó el volcado del XML firmado y de la respuesta SOAP completa a los logs en cada emisión (`SRI::procesar`). El logging ahora usa PSR-3 vía `LoggerTrait` y registra solo los mensajes de error del SRI, sin datos del comprobante.
- **Escritura de debug a disco (alta):** se eliminó `file_put_contents(base_path('storage/app/final_signed.xml'), ...)` en `XadesSignature::sign`, que filtraba el comprobante firmado a disco en cada firma (y acoplaba la librería a Laravel).
- **TLS sin verificar (media):** `RucValidator` ahora verifica el certificado del SRI (`CURLOPT_SSL_VERIFYPEER=true`, `CURLOPT_SSL_VERIFYHOST=2`) al consultar el RUC, evitando ataques MITM.
- **Temporal del certificado (media):** el fallback de OpenSSL CLI usa `tempnam()` (nombre impredecible + permisos 0600) y aplica `chmod(0600)` al PEM que contiene la clave privada descifrada.
- **XXE (defensa en profundidad):** `loadXML` usa `LIBXML_NONET` en la validación XSD y en la firma.

### Fixed
- **Escape XML:** los valores de los comprobantes se insertan ahora como nodos de texto, escapando correctamente `&`, `<`, `>`. Antes, un valor con `&` (p. ej. "ALMACENES J & J") corrompía el XML generado en los 5 generadores.

### Compatibilidad
- Al eliminar el acoplamiento a `Illuminate\Support\Facades\Log` y `base_path()`, la librería ahora **también funciona fuera de Laravel**. La salida firmada no cambia.

### Conocido (diferido a 2.0)
- El atributo `version` de la factura emite "1.1.0"; debería ser "2.1.0" según la ficha técnica/XSD. No se modifica la salida en este parche de seguridad.

## [Unreleased] - 2026-02-01

### Fixed
- **Critical**: Fixed temp file creation in `XadesSignature.php` that was using broken `tmpfile()` approach
  - Changed from `stream_get_meta_data(tmpfile())['uri']` to `sys_get_temp_dir() . '/p12_' . uniqid() . '.p12'`
  - This fix ensures the OpenSSL CLI fallback works correctly on all systems

- **Critical**: Prioritized OpenSSL 1.1 over OpenSSL 3.0+ for legacy certificate support
  - Legacy P12 certificates (pre-2024) from Ecuadorian providers use RC2/3DES encryption
  - OpenSSL 3.0+ rejects these algorithms by default
  - The fallback now tries OpenSSL 1.1 first, then falls back to OpenSSL 3.0+
  - Ensures compatibility with certificates from Uanataca, Security Data, ANF AC, and other providers

### Confirmed Working
- PSR-4 compliant exception classes (each in separate file)
- XSD validation with `processContents="lax"` for signature wildcard
- OpenSSL CLI fallback for certificate reading

### Technical Details

#### Temp File Fix
**Before:**
```php
$tempFile = stream_get_meta_data(tmpfile())['uri'];  // Returns invalid path
```

**After:**
```php
$tempFile = sys_get_temp_dir() . '/p12_' . uniqid() . '.p12';  // Valid temp file path
```

#### OpenSSL Priority Fix
**Before:** Tried OpenSSL 3 first → Failed with legacy certs → Error
**After:** Tries OpenSSL 1.1 first → Success with legacy certs → Falls back to OpenSSL 3 for modern certs

### Testing
Tested with:
- ✅ Legacy certificates (Uanataca 2023-2024)
- ✅ Modern certificates (Uanataca 2025+)
- ✅ macOS with Homebrew OpenSSL installations
- ✅ Production and test SRI environments

### Credits
Fixes identified and tested in production environments:
- GoTicket (ticketing system)
- Amephia Gym (gym management system)
