```csharp
/// <summary>
/// Cancelar un documento.
/// </summary>
/// <param name="idDocumento">El id del documento a cancelar.</param>
/// <param name="contrasenaCertificado">La contrasena del certificado.</param>
/// <param name="motivoCancelacion">El codigo de motivo de cancelacion.</param>
/// <param name="uuidRemplazo">El UUID de reemplazo si se requiere.</param>
public static void CancelarDocumento(int idDocumento, string contrasenaCertificado, string motivoCancelacion, string uuidRemplazo)
{
    // Buscar el documento
    ComercialSdk.fBuscarIdDocumento(idDocumento).TirarSiEsError();

    // Ingregar la contrasena del certificado
    ComercialSdk.fCancelaDoctoInfo(contrasenaCertificado).TirarSiEsError();

    // Cancelar el documento
    ComercialSdk.fCancelaDocumentoConMotivo(motivoCancelacion, uuidRemplazo).TirarSiEsError();
}
```