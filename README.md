# verifactu-shopify

> **In English.** Open-source connector between Shopify and VERI\*FACTU, the Spanish Tax Agency (AEAT) system for registering invoices. It turns Shopify orders into invoice records (simplified, full and corrective) and submits them to the AEAT through the [mdiago/VeriFactu](https://github.com/mdiago/VeriFactu) library.
>
> - **Stateless by design.** Records are hash-chained and the AEAT is the source of truth for the chain, so a fresh container picks up where the last one left off.
> - **Certificate handling without a cloud SDK.** The client certificate is loaded in memory from a mounted secret file; on Linux the private key never touches disk.
> - **.NET 10**, with CI on Linux, macOS and Windows.
>
> **Status: in development, tested only against the AEAT pre-production environment.** The rest of this README, the issues and the milestones are in Spanish, because the users are Spanish businesses.

Conector entre Shopify y VERI\*FACTU, el sistema de la Agencia Tributaria (AEAT) para registrar facturas. Convierte los pedidos de una tienda Shopify en registros de facturación —simplificadas, completas y rectificativas— y los envía a la AEAT con la librería [mdiago/VeriFactu](https://github.com/mdiago/VeriFactu).

> **Estado: en desarrollo. No lo uses para facturar.** Por ahora solo se prueba contra el entorno de preproducción de la AEAT, que no tiene efectos fiscales. El avance está en los [milestones](https://github.com/alvaromongon/verifactu-shopify/milestones).

## De un vistazo

```bash
dotnet test --max-parallel-test-modules 1                    # tests unitarios y de componente
dotnet run --project src/VerifactuShopify -- sincronizar     # una pasada contra preproducción
```

- **Qué hace**: cada ejecución lee de la AEAT lo ya enviado, pide a Shopify los pedidos pagados y envía un registro por cada pedido que aún no lo tenga ([Sincronización con Shopify](#sincronización-con-shopify)).
- **Cómo se despliega**: como tarea periódica sin estado, con el certificado entregado como fichero de secreto ([Despliegue como tarea periódica](#despliegue-como-tarea-periódica)).
- **Calidad**: tests unitarios y de componente con Shopify y la AEAT simulados, cobertura de líneas mínima del 80 %, analizadores con avisos como errores, CodeQL y auditoría de dependencias, todo comprobado en CI en Linux, macOS y Windows ([Puertas de calidad](#puertas-de-calidad)).

## Aviso legal

Este repositorio **no es un sistema informático de facturación (SIF) certificado** y se entrega **sin declaración responsable**.

Según la [FAQ de la AEAT](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/certificacion-sistemas-informaticos-declaracion-responsable.html), la empresa que integra código abierto en su sistema de facturación es quien debe emitir la declaración responsable e indicar qué componentes usa. Si despliegas este código para facturar, **tú eres el productor de tu SIF** y respondes de su cumplimiento.

Nada de lo que hay aquí es asesoramiento fiscal. Consulta con tu asesor antes de usarlo en producción.

## Dependencia: mdiago/VeriFactu

- **Versión fijada: 1.0.69.** Solo se usan versiones para las que el autor ha publicado declaración responsable ([listado](https://github.com/mdiago/VeriFactu/tree/main/NetFramework/Doc/Legal)). Antes de subir de versión hay que comprobar que existe la de la nueva; un test lo recuerda.
- **Licencia: AGPL-3.0 con una cláusula adicional de Irene Solutions SL**, que exige comprar licencia comercial si la librería se usa en una actividad comercial sin publicar el código fuente (por ejemplo, un servicio de pago o un producto cerrado). Está en la cabecera de sus ficheros; léela antes de usar este conector con fines comerciales.

## Alcance previsto

| Tipo | Cuándo |
|---|---|
| F2 | Pedido sin NIF del cliente: factura simplificada |
| F1 | Pedido con NIF: factura completa |
| F3 | Factura completa que sustituye a una simplificada ya enviada |
| R5 | Devolución o corrección de una simplificada |
| R1 / R4 | Devolución o corrección de una factura completa |
| Anulación | Registro emitido por error, por ejemplo un pedido procesado dos veces |

## Requisitos

- .NET 10 SDK
- Linux, macOS o Windows. CI prueba los tres en cada cambio.

## Compilar y probar

```bash
dotnet test --max-parallel-test-modules 1
.githooks/pre-push    # la misma comprobación que CI: formato, build, tests y cobertura
```

El primer build activa los hooks versionados (`git config core.hooksPath .githooks`), así que `git push` ejecuta `.githooks/pre-push` y no sube nada si falla.

Los tests no necesitan certificado ni salen a la AEAT: los que cargan un `.pfx` crean uno autofirmado.

- `tests/VerifactuShopify.UnitTests`: tests unitarios.
- `tests/VerifactuShopify.ComponentTests`: ejecutan la sincronización y los comandos contra Shopify y la AEAT simulados con WireMock. La librería envía a donde indique `Settings.Current.VeriFactuEndPointPrefix`, que los tests apuntan al servicio simulado.
- Los dos proyectos se ejecutan uno detrás de otro porque comparten la carpeta de cadenas de VeriFactu. Los tests que necesitan esa carpeta vacía se saltan en una máquina que ya tenga cadenas reales; en CI siempre se ejecutan.

## Estructura del proyecto

```
src/VerifactuShopify/
  Aeat/           certificado, sistema informático y cadena de registros contra la AEAT
  Configuration/  lectura de la configuración y cultura del proceso
  Invoicing/      regla de facturación, serie y mapeo de pedido a factura
  Shopify/        cliente GraphQL de Shopify y lectura de sus pedidos
  Storage/        almacenamiento de objetos (S3 y compatibles, Azure Blob) con escrituras condicionales; solo lo usa el cerrojo, y aún no desde el host
  Sync/           una pasada de la sincronización, su configuración y el cerrojo por emisor
  Program.cs      comandos de la línea de comandos
build/
  coverage.sh     puerta de cobertura de líneas
  lowered-bar.py  guard de listón bajado (de la skill quality-baseline)
docs/
  agents/         ciclo de las issues con agentes
  decisions/      decisiones de arquitectura (ADR)
  referencias-aeat.md  fuentes normativas y técnicas de la AEAT
tests/
  VerifactuShopify.UnitTests/       mismas carpetas que src
  VerifactuShopify.ComponentTests/  mismas carpetas que src, contra servicios simulados
    TestDoubles/                    servicios simulados y utilidades compartidas
```

Cada proyecto de tests replica las carpetas y los namespaces de `src`. Lo compartido entre tests va en `TestDoubles/`, que es la única carpeta que no replica `src`.

## Convenciones de desarrollo

- **TDD**: primero un test que falla, después el mínimo código que lo pasa, y luego se refactoriza.
- **Código en inglés**: identificadores y comentarios siguen las convenciones de Microsoft para .NET. Los mensajes para el usuario, este README, las issues y los commits van en español.
- **Configuración central**: `Directory.Build.props` (analizadores con avisos como errores), `Directory.Packages.props` (versiones de los paquetes; un `PackageReference` nunca lleva `Version`) y `.editorconfig`, que el build aplica.
- **Dependencias bloqueadas**: los `packages.lock.json` se suben con cada cambio de paquetes, y CI restaura en modo bloqueado.
- **Un PR por paso**: el plan está en las issues y los [milestones](https://github.com/alvaromongon/verifactu-shopify/milestones).
- **Decisiones de arquitectura**: se registran como ADR en [`docs/decisions/`](docs/decisions/README.md) y se proponen en un PR. La issue enlaza el ADR, y la revisión del PR es la discusión.
- **Desarrollo asistido por IA**: se trabaja con Claude Code como asistente de programación. [`CLAUDE.md`](CLAUDE.md) recoge las reglas que sigue en este repositorio, y [`docs/agents/workflow.md`](docs/agents/workflow.md) explica el ciclo de las issues: labels, clasificación, refinado, implementación y revisión.

## Certificado

La AEAT solo acepta certificados de una autoridad reconocida, también en preproducción; uno autofirmado se rechaza. Además, el titular del certificado tiene que ser una de estas figuras o el envío se rechaza con **error 4112** ([preguntas técnicas frecuentes de la AEAT](https://sede.agenciatributaria.gob.es/Sede/impuestos-tasas/iva/iva-libros-registro-iva-traves-aeat/preguntas-tecnicas-frecuentes.html)):

| Titular | Notas |
|---|---|
| El obligado tributario | Certificado de persona física a su propio nombre |
| Un apoderado para el trámite | Mediante el apoderamiento **IZ860** («Remisión y consulta de registros de facturación por servicio web»). IZ862 e IZ863 son para la app gratuita de la AEAT y no sirven para un programa externo |
| Un colaborador social | — |
| Un sucesor | — |

Sirven tanto los certificados de persona física y de representante como los **sellos electrónicos de persona jurídica** (tipo 4 y 8 en @firma), que la AEAT menciona expresamente para procesos automatizados de máquina a máquina. Para un despliegue desatendido, un sello tiene la ventaja de no exponer la identidad de ninguna persona física; la elección concreta es de quien despliega este conector, no de este repositorio.

De quién es el certificado en cada despliegue es una decisión de la empresa que lo despliega, no de este repositorio: aquí solo se documenta lo que el sistema acepta.

En local, la configuración va en `dotnet user-secrets`, fuera del repositorio. Hay dos formas de indicar el certificado; usa solo una:

- **Instalado en el llavero de macOS (recomendado en local):** por su huella SHA-1, sin fichero ni contraseña. `security find-identity -v -p ssl-client` lista las huellas.

  ```bash
  dotnet user-secrets set "VeriFactu:CertificateThumbprint" "<huella>" --project src/VerifactuShopify
  ```

- **Fichero `.pfx`:** `VeriFactu:CertificatePath` con la ruta y `VeriFactu:CertificatePassword` con la contraseña.

Para enviar hacen falta también el emisor de las facturas y el productor del sistema informático. Sin estos últimos, la librería declararía como productor a Irene Solutions, la autora de la librería. En preproducción, con un certificado personal, usa tu propio NIF en ambos para evitar el error 4112:

| Clave | Valor |
|---|---|
| `VeriFactu:Emisor:NIF` / `VeriFactu:Emisor:Nombre` | Obligado a expedir la factura |
| `VeriFactu:SistemaInformatico:NIF` / `…:NombreRazon` | Productor del SIF |
| `VeriFactu:SistemaInformatico:NumeroInstalacion` | Identificador de esta instalación |

Comandos, todos solo contra preproducción:

```bash
dotnet run --project src/VerifactuShopify -- certificado
```

```bash
dotnet run --project src/VerifactuShopify -- enviar-f2
```

```bash
dotnet run --project src/VerifactuShopify -- anular <numserie> <dd-mm-aaaa>
```

```bash
dotnet run --project src/VerifactuShopify -- consultar <aaaa> <mm>
```

```bash
dotnet run --project src/VerifactuShopify -- cadena
```

```bash
dotnet run --project src/VerifactuShopify -- sincronizar
```

`certificado` no envía nada, y `consultar` y `cadena` solo leen de la AEAT. La primera vez que un comando habla con la AEAT, macOS pide permiso para usar la clave del llavero. Si no se concede a tiempo, la conexión falla con un timeout.

- **`consultar`** lista lo que la AEAT tiene del emisor en un mes: por cada factura, su último registro con su huella y su encadenamiento.
- **`cadena`** muestra el último registro de la cadena según la AEAT y el local, y termina con error si no coinciden.
- **`enviar-f2` y `anular`** leen primero la cadena de la AEAT (ver [Cadena de registros](#cadena-de-registros)).
- **`sincronizar`** envía los pedidos pagados de Shopify que aún no tengan registro (ver [Sincronización con Shopify](#sincronización-con-shopify)).

## Sincronización con Shopify

`sincronizar` lee los pedidos pagados de la tienda y envía a la AEAT un registro por cada uno que aún no lo tenga. No sustituye a la facturación de la tienda: por ahora solo va a preproducción. Cada ejecución hace una sola pasada. Lo previsto es lanzarla cada pocos minutos, con un cronjob o similar, y nunca dos a la vez para el mismo emisor: lo impide el [cerrojo](#cerrojo-entre-ejecuciones) (hasta que [#55](https://github.com/alvaromongon/verifactu-shopify/issues/55) enlace el bucket, solo lo impiden `concurrencyPolicy: Forbid` o `flock`). El diseño está en [#4](https://github.com/alvaromongon/verifactu-shopify/issues/4).

### App de Shopify

- **Se crea en el [Dev Dashboard](https://dev.shopify.com)**, en la misma organización que la tienda, y se instala en ella.
- **Solo pide `read_orders`** y ningún dato protegido de cliente. El permiso tiene que estar en una versión **publicada** de la app y aprobado en la tienda: si no, el token llega sin permisos y el conector lo indica. [`shopify.app.example.toml`](shopify.app.example.toml) es la plantilla. El `shopify.app.toml` real no se sube al repositorio.
- **El token se pide en cada ejecución** con el client ID y el secreto ([client credentials grant](https://shopify.dev/docs/apps/build/authentication-authorization/client-credentials-grant)). No se guarda en ningún sitio. Esta vía solo funciona si la app y la tienda están en la misma organización.

### Configuración

| Clave | Valor |
|---|---|
| `Shopify:Tienda` | Dominio `*.myshopify.com` de la tienda, no el público. Está en el admin, en Configuración > Dominios |
| `Shopify:ClientId` / `Shopify:ClientSecret` | Credenciales de la app en el Dev Dashboard |
| `Sincronizacion:Desde` | Fecha y hora de corte, p. ej. `2026-09-23T00:00:00+02:00`. Los pedidos cobrados antes no se facturan |
| `Sincronizacion:MargenMinutos` | Espera desde el cobro antes de facturar. Por defecto, 10 |
| `Facturacion:Prefijo` | Prefijo de la serie, solo letras y dígitos, p. ej. `PRE` |
| `Facturacion:Semilla` | Opcional, `aaaa:n`: último número usado ese año fuera del conector. Solo si se continúa una serie existente (ver abajo) |
| `Facturacion:LimiteSimplificada` | Importe máximo de una F2. Por defecto, 400 |

### Qué se factura

- **Un pedido se factura cuando**:
  - está pagado;
  - no está cancelado ni es de prueba;
  - se cobró después de la fecha de corte;
  - y ha pasado el margen.
- **Un reembolso anterior a la factura la deja fuera.** Esos pedidos llegarán con [#5](https://github.com/alvaromongon/verifactu-shopify/issues/5).
- **Todo sale como F2** hasta que el checkout recoja el NIF.
- **Algunos pedidos no se envían y se informan para revisarlos a mano**, y la ejecución termina con código 2:
  - una línea sin IVA o con más de un tipo;
  - un pedido editado después del checkout;
  - un pedido por encima del límite de la F2.

  No gastan número. Vuelven a salir en cada ejecución hasta que se resuelvan.
- **Serie propia**, `{prefijo}-{aaaa}-{nnnnnn}`, compartida por F1 y F2. Se reinicia cada año. El último número usado se lee de la AEAT.
  - **Con una serie nueva no hace falta semilla**: empieza en 1. Es el caso de preproducción, con su propio prefijo.
  - **Al pasar a producción hay que decidir** si se continúa la serie con la que la tienda ya facturaba o se abre una nueva. El Reglamento de facturación (RD 1619/2012, art. 6.1.a) exige numeración correlativa dentro de cada serie y admite series separadas «cuando existan razones que lo justifiquen». Consúltalo con tu asesor ([#4](https://github.com/alvaromongon/verifactu-shopify/issues/4#issuecomment-5796211394)).
  - **Para continuar una serie existente**, `Facturacion:Semilla` indica el último número usado. El formato del número tiene que ser el mismo, y desde el corte toda venta tiene que entrar como pedido de Shopify, porque las ventas que no pasan por el conector gastarían números de la misma serie.
- **Fecha de expedición**: el día en que se envía.

### Sin duplicados y sin estado

La descripción de cada registro empieza por el pedido: `Pedido #1001 (5812345678901): …`. Antes de enviar, el conector lee de la AEAT los registros de su sistema informático del mes actual y del anterior, y no vuelve a facturar ningún pedido que aparezca en ellos. Cuentan también los de facturas anuladas. No se usa `RefExterna` porque la librería lo sobrescribe ([mdiago/VeriFactu#294](https://github.com/mdiago/VeriFactu/issues/294)).

- **Si un envío se queda sin respuesta**, la siguiente ejecución lo comprueba en la AEAT: si no llegó, lo envía otra vez con el mismo número.
- **Si la AEAT rechaza un registro**, la ejecución se para y termina con error.

### Cerrojo entre ejecuciones

Dos ejecuciones a la vez para el mismo emisor encadenarían sobre la misma cabeza y romperían la cadena, y `concurrencyPolicy: Forbid` no cubre una ejecución manual ni dos despliegues sobre el mismo emisor. Por eso cada pasada toma un cerrojo antes de hacer nada, ni siquiera cargar la cadena ([ADR-0002](docs/decisions/0002-estado-de-la-cadena-en-almacenamiento-externo.md)).

- **Dónde está**: un objeto por emisor en el bucket, bajo el prefijo `locks/` (que no usa nada más), con el emisor escapado como un solo segmento de la clave. Se toma con una escritura «crear si no existe» y se renueva, se quita a uno caducado y se suelta con «sustituir si no ha cambiado».
- **Caducidad**: va dentro del objeto (10 minutos). Una ejecución que muere deja un cerrojo que se libera solo; no se usa *lease* de Blob. Si el cerrojo ya es de otra ejecución, la pasada se detiene sin enviar más y termina con error.
- **Renovación**: la pasada renueva el cerrojo también durante la lectura (tras consultar la cadena, tras cada consulta de series del año y tras listar los pedidos de Shopify) y antes de cada registro, no solo antes de cada envío. Para no escribir en cada paso, solo renueva cuando ha pasado la mitad de la caducidad desde la última escritura, y siempre antes de un envío si quedan menos de 2 minutos (`OrderSync.SendTimeout`, el máximo que se espera una respuesta de la AEAT; la librería no expone el suyo, así que es una estimación prudente, sin medir). Ya no se confirma que el cerrojo sigue siendo nuestro antes de cada envío, solo cuando toca renovar.
- **Margen de desfase**: otra ejecución solo toma un cerrojo cuando ha pasado su caducidad más 60 s (`IssuerLock.ClockSkewMargin`, valor de partida a validar), para que un reloj algo atrasado no deje a dos ejecuciones con él a la vez. Un cerrojo soltado no espera el margen: se escribe ya caducado.
- **Caducidad imposible**: si el cerrojo ocupado caduca más lejos que la caducidad normal más el margen (un reloj adelantado o un registro corrupto), la pasada no lo toma ni lo trata como ocupado: termina con 1 y la salida dice qué objeto es (`Cerrojo: el objeto 'locks/…' caduca el …`) y que se revise el reloj o se expire a mano.
- **Error al comprobar una escritura**: si falla una escritura condicional y también la lectura que comprueba si llegó, el error que se propaga es el de la escritura, como causa interna de una `LockWriteException` (una `InvalidOperationException`, así que el programa la imprime y termina con 1); el error de la lectura queda en `LockWriteException.ReadError`.
- **Si está ocupado**: la pasada no envía nada, lo dice en la salida (`Cerrojo: ocupado por otra ejecución hasta …`) y termina con 0, porque no es un fallo.
- **Conflicto al adquirirlo**: S3 puede contestar 409 `ConditionalRequestConflict` a dos escrituras simultáneas sin que ninguna haya ganado todavía. Se trata como ocupado: la pasada se salta, lo dice en la salida (`Cerrojo: conflicto al adquirirlo …`, distinto de un error) y la siguiente lo reintenta.
- **Tras un error de red en una escritura**, el cerrojo lee el objeto de vuelta antes de decidir si llegó, y no lo da por ganado ni por perdido a ciegas.
- **Si se pierde, no se pierden registros, pero no es inocuo**: la cabeza de la cadena se lee de la AEAT, así que una pasada detenida más allá de los 10 minutos (no hay *fencing token*) puede despertar y encadenar sobre una cabeza que otra ya usó, hasta que renueve y se entere.
- **Relojes sincronizados**: la caducidad la juzga el reloj de quien lee el cerrojo, así que los equipos deben estar sincronizados (NTP); el margen cubre un desfase pequeño, no un reloj mal puesto.
- **Sin bucket configurado** el cerrojo no se usa y la salida lo dice (`Cerrojo: sin almacén configurado …`). Enlazar el bucket con la configuración es [#55](https://github.com/alvaromongon/verifactu-shopify/issues/55).

### Almacenamiento de objetos

El cerrojo (y, más adelante, el estado de la cadena) vive en un almacenamiento de objetos con escrituras condicionales. Hay dos implementaciones de la misma interfaz (`IObjectStore`), y las dos pasan los mismos tests de contrato contra un doble HTTP sobre WireMock, sin emuladores ni Docker:

- **S3 y compatibles** (`S3ObjectStore`): las credenciales salen de la cadena estándar del SDK de AWS (variables `AWS_*`, perfil, rol).
- **Azure Blob** (`AzureBlobObjectStore`): se indica la URL de la cuenta (`https://<cuenta>.blob.core.windows.net`) y el contenedor. Las credenciales salen de `DefaultAzureCredential` (SDK `Azure.Identity`): identidad gestionada en Azure y en AKS con *workload identity*, o las variables `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` y `AZURE_CLIENT_SECRET` (o `AZURE_CLIENT_CERTIFICATE_PATH`) fuera de Azure. La identidad necesita el rol *Storage Blob Data Contributor* sobre el contenedor. Nunca se leen de la configuración ni se usan claves de cuenta.

Las condiciones son las mismas en los dos: `If-None-Match: *` para crear si no existe e `If-Match` con el ETag para sustituir si no ha cambiado; en Blob no se usa *lease*. Una condición no cumplida es un resultado normal; un fallo de red, de servicio o de credenciales es una excepción. Una escritura condicional no se reintenta dentro del SDK, porque repetir una escritura cuya respuesta se perdió se contestaría como condición no cumplida aunque la hiciera este mismo llamador; el cerrojo lee el objeto de vuelta para resolver ese caso. Elegir el proveedor desde la configuración del host es [#55](https://github.com/alvaromongon/verifactu-shopify/issues/55).

### Códigos de salida

| Código | Significado |
|---|---|
| 0 | Todo enviado, o nada que enviar (también si otra ejecución tiene el cerrojo) |
| 1 | Error: la AEAT rechazó un registro, Shopify o la AEAT no respondieron, o la configuración no es válida. Hay que mirarlo |
| 2 | Todo lo que se podía enviar se envió, pero quedan pedidos para revisar a mano |

Separar el 2 del 1 sirve para que la alerta del planificador salte solo cuando algo se rompe. Un pedido pendiente de revisión vuelve a salir en cada ejecución hasta que se resuelve.
- **Un conector parado más de un mes pierde pedidos.** Los cobrados antes del mes anterior ya no se pueden comprobar, así que no se facturan solos.

## Despliegue

En un despliegue el certificado no sale del almacén del sistema: llega como **fichero de secreto**, se carga en memoria y se le entrega a la librería sin instalarlo ni copiarlo a ninguna parte. La configuración va por variables de entorno, que tienen prioridad sobre `dotnet user-secrets`. Estas son las de los secretos; la lista completa está en [Despliegue como tarea periódica](#despliegue-como-tarea-periódica):

| Variable | Valor |
|---|---|
| `VeriFactu__CertificatePath` | Ruta al `.pfx` montado |
| `VeriFactu__CertificatePasswordPath` | Ruta al fichero con su contraseña |
| `VeriFactu__CertificatePassword` | Alternativa a la anterior, pero el entorno de un proceso se filtra con más facilidad que un fichero |
| `Shopify__ClientSecretPath` | Ruta al fichero con el secreto de la app de Shopify (o `Shopify__ClientSecret`, con la misma salvedad) |

Cualquier plataforma sabe entregar un fichero a un proceso: un Secret montado en Kubernetes, `secrets` en Docker, `LoadCredential=` en systemd, el agente de Vault o el CSI driver de cualquier nube. Así no hace falta el SDK de ningún proveedor.

**Solo en Linux la clave privada no llega a tocar el disco.** Se carga con `EphemeralKeySet`, que macOS no admite —no sabe cargar una clave sin un llavero, y eso exige escribir— y que en Windows impide autenticarse contra la AEAT. En esos dos sistemas la clave pasa por el almacén del usuario y se borra al liberar el certificado: sirven para desarrollo, no para el despliegue.

El proceso avisa por la salida de error cuando al certificado le quedan 30 días o menos, y falla si ya ha caducado. La AEAT no avisa.

**Huso horario:** los registros se fechan con la hora local del proceso, que tiene que ser la del territorio desde el que se expiden las facturas (art. 7.e de la Orden HAC/1177/2024). Un contenedor usa UTC si no se indica otra cosa: hay que arrancarlo con `TZ=Europe/Madrid` (o `Atlantic/Canary`) y con los datos de zonas horarias, que las imágenes `mcr.microsoft.com/dotnet/runtime` ya traen. Los comandos de envío muestran el huso que están usando.

## Despliegue como tarea periódica

`sincronizar` hace una sola pasada y termina. Se despliega como una tarea periódica: un `CronJob` de Kubernetes, un temporizador de systemd, cron o el planificador de cualquier nube. Todavía no hay imagen publicada ([#23](https://github.com/alvaromongon/verifactu-shopify/issues/23)).

### Variables de entorno

Cada clave de configuración pasa a variable de entorno cambiando `:` por `__`: `Facturacion:Prefijo` es `Facturacion__Prefijo`. Los secretos llegan como fichero, con la variable terminada en `Path`.

| Variable | | Valor |
|---|---|---|
| `VeriFactu__CertificatePath` | Secreto, fichero | `.pfx` del certificado ([Certificado](#certificado)) |
| `VeriFactu__CertificatePasswordPath` | Secreto, fichero | Contraseña del `.pfx` |
| `VeriFactu__Emisor__NIF` / `VeriFactu__Emisor__Nombre` | Obligatoria | Obligado a expedir las facturas |
| `VeriFactu__SistemaInformatico__NIF` / `…__NombreRazon` | Obligatoria | Productor del SIF |
| `VeriFactu__SistemaInformatico__NumeroInstalacion` | Obligatoria | Fijo para siempre y distinto en cada instalación ([Cadena de registros](#cadena-de-registros)) |
| `Shopify__Tienda` | Obligatoria | Dominio `*.myshopify.com` |
| `Shopify__ClientId` | Obligatoria | Client ID de la app |
| `Shopify__ClientSecretPath` | Secreto, fichero | Secreto de la app |
| `Sincronizacion__Desde` | Obligatoria | Fecha de corte, con su desfase: `2026-09-23T00:00:00+02:00` |
| `Sincronizacion__MargenMinutos` | Opcional | Por defecto, 10 |
| `Facturacion__Prefijo` | Obligatoria | Prefijo de la serie |
| `Facturacion__Semilla` | Opcional | Solo si se continúa una serie existente |
| `Facturacion__LimiteSimplificada` | Opcional | Por defecto, 400 |
| `TZ` | Obligatoria | `Europe/Madrid` o `Atlantic/Canary` ([Despliegue](#despliegue)) |

Lo que significa cada clave está en [Configuración](#configuración).

### Requisitos

- **Intervalo**: 5 minutos. Es el retraso entre el cobro y la factura, y el margen se suma a él. Entre los dos no deben pasar de 60 minutos ([#12](https://github.com/alvaromongon/verifactu-shopify/issues/12)).
- **Una sola ejecución a la vez** por emisor. El [cerrojo](#cerrojo-entre-ejecuciones) lo garantiza cuando el conector tenga el bucket configurado ([#55](https://github.com/alvaromongon/verifactu-shopify/issues/55)); hasta entonces, en Kubernetes, `concurrencyPolicy: Forbid`; con cron, `flock`.
- **Carpeta de datos de VeriFactu vacía y con permiso de escritura** en cada ejecución (en Linux, `/usr/share/VeriFactu`). No hace falta conservarla: un volumen temporal basta ([Datos locales de VeriFactu](#datos-locales-de-verifactu)).
- **Códigos de salida**: 1 es un error; 2 son pedidos para revisar a mano ([Códigos de salida](#códigos-de-salida)). Casi ningún planificador distingue el 2 del 1. Si no quieres que el 2 cuente como fallo:
  - con systemd, `SuccessExitStatus=2`;
  - en Kubernetes o cron, envuelve el comando, como en el ejemplo.

  El aviso de los pedidos pendientes sigue en la salida.

### Ejemplo: `CronJob` de Kubernetes

Es una plantilla, no un manifiesto probado. La imagen es la que salga de #23.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: verifactu-shopify
spec:
  schedule: "*/5 * * * *"
  concurrencyPolicy: Forbid        # Nunca dos ejecuciones a la vez (hasta el cerrojo, #55)
  startingDeadlineSeconds: 120
  jobTemplate:
    spec:
      backoffLimit: 0              # Sin reintento inmediato: la siguiente ejecución retoma desde la AEAT
      activeDeadlineSeconds: 240   # Menos que el intervalo
      template:
        spec:
          restartPolicy: Never
          securityContext:
            runAsNonRoot: true
            runAsUser: 1654
            fsGroup: 1654
          containers:
            - name: sincronizar
              image: <imagen del conector>
              # El 2 (pedidos para revisar) no marca el Job como fallido; el aviso queda en el log.
              command: ["sh", "-c", "dotnet VerifactuShopify.dll sincronizar; c=$?; [ $c -eq 2 ] && exit 0; exit $c"]
              envFrom:
                - configMapRef:
                    name: verifactu-shopify     # Todas las variables que no son secretos
              env:
                - name: VeriFactu__CertificatePath
                  value: /run/secrets/verifactu/certificado.pfx
                - name: VeriFactu__CertificatePasswordPath
                  value: /run/secrets/verifactu/certificado.pass
                - name: Shopify__ClientSecretPath
                  value: /run/secrets/verifactu/shopify-client-secret
              volumeMounts:
                - name: secretos
                  mountPath: /run/secrets/verifactu
                  readOnly: true
                - name: datos
                  mountPath: /usr/share/VeriFactu   # Vacía en cada ejecución: sin estado (#12)
          volumes:
            - name: secretos
              secret:
                secretName: verifactu-shopify
                defaultMode: 0440          # Legibles por el grupo de fsGroup, no por otros
            - name: datos
              emptyDir: {}
```

## Cadena de registros

Cada registro lleva la huella del anterior. La AEAT es la fuente de verdad de esa cadena: antes de enviar o anular, el conector consulta el último registro de su sistema informático en el mes actual y en el anterior, y continúa desde él. Así el despliegue no necesita guardar estado entre ejecuciones (decisión en [ADR-0001](docs/decisions/0001-aeat-fuente-de-verdad-de-la-cadena.md)).

- **Sin cadena local** (un contenedor recién creado), se carga la de la AEAT. La carpeta de cadenas tiene que estar vacía.
- **Con cadena local** (desarrollo), solo se comprueba que coincide con la de la AEAT. Si no coincide, no se envía nada. Pasa, por ejemplo, después de enviar desde otra máquina. Si la AEAT tiene razón, basta con mover la carpeta `Blockchains` de los datos locales.
- **Un registro rechazado o sin respuesta sale de la cadena local**: la cadena local tiene que seguir a la de la AEAT, que no tiene el rechazado y puede no tener el que quedó sin respuesta (la siguiente ejecución lo comprueba). El conector lo fija así aunque la librería los conserve por defecto desde la 1.0.69. Los conservará cuando la cadena se guarde fuera del contenedor ([ADR-0002](docs/decisions/0002-estado-de-la-cadena-en-almacenamiento-externo.md), [#40](https://github.com/alvaromongon/verifactu-shopify/issues/40)).
- **El mismo NIF puede facturar desde otros sistemas**, como el TPV de Shopify, y cada uno tiene su propia cadena. El conector solo mira los registros de su sistema: el NIF del productor, `IdSistemaInformatico` y `NumeroInstalacion`. Por eso el número de instalación tiene que ser fijo y no repetirse nunca.
- **Si el último registro tiene más de un mes, hoy no se encuentra**: el siguiente saldría como primer registro y la cadena quedaría rota. Pasa si la tienda pasa más de un mes sin ventas o el conector está parado. Pendiente en [#22](https://github.com/alvaromongon/verifactu-shopify/issues/22).
- **Solo se anulan facturas del mes actual o del anterior**, que son los dos meses que se consultan. Lo más antiguo se corrige con una rectificativa.
- **Dos ejecuciones a la vez para el mismo emisor romperían la cadena.** Lo impide el [cerrojo](#cerrojo-entre-ejecuciones), que el host usará en cuanto se configure el bucket ([#55](https://github.com/alvaromongon/verifactu-shopify/issues/55)): hasta entonces no puede haber más de una a la vez.

## Datos locales de VeriFactu

La librería guarda su configuración, la cadena de bloques y los registros en una carpeta fija, y la crea en cuanto se usa. Desde la 1.0.68 se puede cambiar con `VeriFactuEnvironment.Path`, pero el conector todavía no lo usa ([#40](https://github.com/alvaromongon/verifactu-shopify/issues/40)):

| Sistema | Carpeta |
|---|---|
| macOS | `~/Library/Application Support/VeriFactu` |
| Linux | `/usr/share/VeriFactu` |
| Windows | `C:\ProgramData\VeriFactu` |

- En Linux el usuario que ejecuta la aplicación necesita permiso de escritura en esa carpeta ([mdiago/VeriFactu#273](https://github.com/mdiago/VeriFactu/issues/273)). CI la crea antes de los tests.
- En modalidad VERI\*FACTU no hace falta conservar esa carpeta: los registros ya los tiene la AEAT, y la cadena se lee de ella en cada envío. En desarrollo, si se conserva, tiene que coincidir con la de la AEAT.
- La librería escribe y lee esas fechas con la configuración regional del proceso, así que la aplicación la fija a `es-ES`. Sin eso, una cadena escrita en una máquina no se puede leer en otra: un contenedor con la configuración invariante lee `17/09/2026` como mes 17 y falla al iniciarse.

## SLO de una pasada

El conector no es un servicio que atienda peticiones, sino una tarea periódica, así que los objetivos se refieren a una pasada de `sincronizar`:

| Objetivo | Valor |
|---|---|
| Pasada normal, con 10 pedidos pendientes | < 10 s |
| Pasada con acumulación, con 200 pedidos pendientes (vuelta tras una parada) | < 2 min |
| Errores | 0: la pasada termina con código 0 |
| Protección de Shopify | 1 token + 1 consulta de estados por cada 50 pedidos + 1 lectura por pedido pendiente |
| Protección de la AEAT | como mucho 1 consulta por mes transcurrido del año + 1 envío por pedido pendiente |

- **Cómo se mide**: con [`tests/VerifactuShopify.LoadTests`](tests/VerifactuShopify.LoadTests), que ejecuta la pasada contra los mismos servicios simulados que los tests de componente, con latencias de 100 ms para Shopify y 300 ms para la AEAT.
- **Entorno de referencia**: un runner `ubuntu-latest` de GitHub.
- **Cuándo se ejecuta**: bajo demanda, tras cambios que afecten a una pasada, desde el workflow [*Load test*](.github/workflows/load-test.yml). Publica el informe en el resumen de la ejecución.
- **En local**:

  ```bash
  LOAD_TEST=true dotnet test --project tests/VerifactuShopify.LoadTests -c Release
  ```

- **Consultas a la AEAT**: normalmente son 2, el mes actual y el anterior. Si la serie aún no tiene ningún número ese año, el conector busca el último mes a mes hacia atrás, hasta enero.
- **Envíos a la AEAT**: hoy se hace uno por pedido. Cambiará con el control de flujo de la AEAT ([#30](https://github.com/alvaromongon/verifactu-shopify/issues/30)), y con él este objetivo.

**Calibración.** En el entorno de referencia, la pasada normal tarda 7,0 s y la de 200 pedidos 85,9 s: unos 0,4 s por pedido, sobre todo por las latencias simuladas (en un Mac con Apple Silicon, 7,4 s y 85,8 s). Los objetivos dejan un margen de 1,4× sobre esas mediciones.

## Puertas de calidad

| Comprobación | Local (`pre-push`) | CI |
|---|:-:|:-:|
| Listón no bajado: sin tests saltados o borrados, umbrales más laxos ni supresiones nuevas | ✅ | ✅ en cada PR |
| Formato (`dotnet format --verify-no-changes`) | ✅ | ✅ |
| Build con analizadores y avisos como errores | ✅ | ✅ |
| Tests unitarios y de componente | ✅ | ✅ Linux, macOS y Windows |
| Cobertura de líneas ≥ 80 % | ✅ | ✅ |
| Restore bloqueado y paquetes vulnerables | | ✅ |
| Forma del despliegue: contenedor Linux con el certificado como secreto | | ✅ |
| Análisis estático con CodeQL | | ✅ |
| SLO de una pasada | | ✅ bajo demanda |

- **Solo lo necesario**: los jobs de CI y CodeQL solo se ejecutan cuando cambian ficheros que les afectan ([`.github/path-filters.yml`](.github/path-filters.yml)). Un cambio solo de documentación los salta, y aun así los checks aparecen como correctos.
- **Listón bajado**: el guard (`build/lowered-bar.py`) compara la rama con su base y falla si salta o borra tests, relaja un umbral de cobertura o de carga, o añade supresiones fuera de los tests (`#pragma warning disable`, `[SuppressMessage]`, `<NoWarn>`, `[ExcludeFromCodeCoverage]`). Si el propietario acepta que el listón se mueva (por ejemplo, una funcionalidad retirada con sus tests), un commit con el trailer `Lowered-bar: <motivo>` acepta los hallazgos: el check pasa y los lista. Solo lo añade el propietario; los agentes nunca lo ponen, así que un PR con ese trailer espera al propietario. Se ejecuta en todos los PR, también en los que solo tocan docs.
- **Actualizaciones**: Dependabot propone las de paquetes NuGet y de GitHub Actions.
- **`main` está protegida** por un ruleset ([definición](.github/rulesets/main.json)):
  - Todo cambio entra por un PR, con los checks `Lowered bar`, `Build & test`, `Tests (Windows)`, `Deployment shape` y `Analyze C#` en verde.
  - `Tests (macOS)` se ejecuta en cada PR pero no es obligatorio. Los runners de macOS de GitHub a veces no tienen capacidad y el job no llega a empezar, y el despliegue es un contenedor Linux. El `pre-push` ya prueba en macOS cada push desde un Mac.
  - La rama tiene que estar al día con `main`, y los hilos de revisión, resueltos.
  - El historial es lineal, y no se admiten push forzados ni borrar la rama.
- **Pendiente**: la imagen de contenedor y su escaneo, en [#23](https://github.com/alvaromongon/verifactu-shopify/issues/23).

## Seguridad

Nunca subas certificados (`.pfx`, `.p12`), sus contraseñas ni tokens de Shopify. El `.gitignore` excluye los formatos habituales, pero no sustituye a revisar lo que subes.

## Licencia

[AGPL-3.0](LICENSE)
