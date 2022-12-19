```csharp
/// <summary>
///     Salda un documento.
/// </summary>
/// <param name="documentoAPagar">Documento al que se le va a aplicar el pago.</param>
/// <param name="documentoPago">El documento de pago.</param>
/// <param name="importe">El importe que se va a aplicar.</param>
/// <param name="fecha">La fecha en que se va a aplicar el pago.</param>
public static void SaldarDocumento(tLlaveDoc documentoAPagar, tLlaveDoc documentoPago, double importe, DateTime fecha)
{
    ComercialSdk.fSaldarDocumento(ref documentoAPagar, ref documentoPago, importe, 1, fecha.ToString(FormatosFechaSdk.Fecha)
        .TirarSiEsError();
}
```