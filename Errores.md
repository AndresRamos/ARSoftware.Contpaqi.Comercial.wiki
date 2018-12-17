# Errores
La mayoría de las funciones del SDK regresan un **int** que representa el resultado de la operación. Si el resultado es "0" la operación fue exitosa. Si el resultado no es "0" entonces ocurrió un error.

En caso de que haya ocurrido algún error es necesario leer el mensaje de error asociado al número.
```csharp
public string LeerError(int sdkResult)
{
    var mensageDelError = new StringBuilder(512);
    ComercialSdk.fError(sdkResult, mensageDelError, 512);
    return mensageDelError.ToString();
}
```
Personalmente por lo general prefiero arrojar una excepción en caso de que haya ocurrido algún error.
Para esto cree una clase para encapsular las excepciones del SDK.
```csharp
public class ContpaqiSdkException : Exception
{
    public int? NumeroErrorSdk { get; set; }

    public ContpaqiSdkException(int? numeroErrorSdk)
    {
        NumeroErrorSdk = numeroErrorSdk;
    }

    public ContpaqiSdkException(int? numeroErrorSdk, string message) : base(message)
    {
        NumeroErrorSdk = numeroErrorSdk;
    }
}
```
Utilizando esta clase puedo crear una función que arroje excepciones cuando haya errores sin necesidad de estar repitiendo código.
```csharp
private void ArrojarExcepcion(int result)
{
    var mensajeError = LeerError(result);
    throw new ContpaqiSdkException(result, mensajeError);
}
```
## Ejemplo
```csharp
public void AbrirEmpresa(string ruta)
{
    var sdkResult = ComercialSdk.fAbreEmpresa(ruta);
    if (sdkResult != 0)
    {
        ArrojarExcepcion(sdkResult)
    }
}
```