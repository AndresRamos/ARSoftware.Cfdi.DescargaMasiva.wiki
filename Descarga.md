# Descripcion
Una vez que la solicitud de descarga fue aceptada y su estado de verificacion es terminada el servicio web nos devolvera los ids de los paquetes de CFDI a descargar. Para descarga estos paquetes mandamos una solicitud de descarga al servicio web.

Antes de poder utilizar el servicio de descarga debemos primero autenticarnos con el servicio web y obtener un token de acceso.

# Crear Solicitud
Para crear una solicitud de descarga utilizamos el metodo estatico `CreateInstance` de la clase `DescargaRequest`.
```csharp
public static DescargaRequest CreateInstace(string packageId, string requestingRfc, AccessToken accessToken)
```
Descripcion de los parametros:
* `PackageId` - Contiene el identificador del paquete que se desea descargar.
* `RequestingRfc` - Contiene el RFC del solicitante que genero la petición de solicitud de descarga masiva.
* `AccessToken` - Token de autorizacion.

# Enviar Solicitud
Para enviar la solicitud de solicitud de descarga al servicio web utilizamos el metodo `SendSoapRequestAsync` del servicio `DescargaService`.
```csharp
public async Task<DescargaResult> SendSoapRequestAsync(DescargaRequest descargaRequest,
                                                       X509Certificate2 certificate,
                                                       CancellationToken cancellationToken = default)
```
Parametros del metodo `SendSoapRequestAsync`:
* `DescargaRequest ` - Solicitud de descarga.
* `X509Certificate2` - Certificado SAT (.pfx).
* `CancellationToken` - Token de cancelacion.

El metodo `SendSoapRequestAsync`:
1. Genera el contenido SOAP de la solicitud HTTP tomando la informacion de `DescargaRequest`.
1. Crea la solicitud HTTP
1. Envia la solicitud HTTP al servicio web.
1. Regresar el resultado de la solicitud HTTP ya deserializado en la clase `DescargaResult`.

# Validar Resultado
La solicitud regresa el resultado `DescargaResult` con las siguientes propiedades:
* `Package` - Representa el paquete que se descargo.
* `RequestStatusCode` - Código de estatus de la solicitud.
* `RequestStatusMessage` - Pequeña descripción del código estatus.
* `HttpStatusCode` - Codigo de estatus de la respuesta HTTP.
* `ResponseContent` - Contenido del mensage de la respuesta HTTP.

Si la solicitud fue exitosa el sevicio web nos regresara un `Package` y un `RequestStatusCode = 5000`. Si la solicitud no fue exitosa no se obtendra un `Package`. Sera necesario validar el valor de las propiedades `RequestStatusCode` y `RequestStatusMessage` para saber que tipo de error marco el servicio web y poder hacer los ajustes necesarios para volver a intentar generar una solicitud de descarga.

# Ejemplo
```csharp
// Autenticarse primero
// Enviar solicitud de descarga
// Enviar Solicitud de verificacion y guardar el paqueteId
string paqueteId = "";

// Buscar servicio en el contenedor de servicios (Dependency Injection)
var descargarSolicitudService = host.Services.GetRequiredService<IDescargaService>();
// Crear solicitud
var descargaRequest = DescargaRequest.CreateInstace(idsPaquete, rfcSolicitante, autenticacionResult.AccessToken);
// Enviar solicitud
DescargaResult? descargaResult = await descargarSolicitudService.SendSoapRequestAsync(descargaRequest,
    certificadoSat,
    cancellationToken);

// Validar resultado
if (!string.IsNullOrEmpty(descargaResult.Package))
{
    // La solicitud fue exitosa
    // Guardar paquetes en directorio local
}
else
{
    // La solicitud fallo y no se genero un RequestId
    Console.WriteLine("Error al enviar la solicitud de solicitud. RequestStatusCode:{0} RequestStatusMessage:{1}", descargaResult.RequestStatusCode, descargaResult .RequestStatusMessage);
}
```