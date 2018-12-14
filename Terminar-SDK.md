# Terminar SDK
```csharp
public void TerminarSdk()
{
    sdk.fTerminaSDK();
}
```
Es importante siempre mandar a llamar la función **fTerminaSDK()** para liberar todos los recursos utilizados por el SDK.

Normalmente esta función se manda a llamar al cerrar o terminar la aplicación o proceso.