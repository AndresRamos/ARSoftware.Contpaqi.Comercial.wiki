# Iniciar SDK Comercial
```csharp
public const string NombreLlaveRegistroComercial = @"SOFTWARE\\Computación en Acción, SA CV\\CONTPAQ I COMERCIAL";
public const string NombrePaqComercial = "CONTPAQ I COMERCIAL";

public int IniciarSdkComercial()
{
    var keySistema = Registry.LocalMachine.OpenSubKey(NombreLlaveRegistroComercial);
    var lEntrada = keySistema.GetValue("DirectorioBase");
    Directory.SetCurrentDirectory(lEntrada.ToString());
    return ComercialSdk.fSetNombrePAQ(NombrePaqComercial);
}

public int IniciarSdkComercial(string usuario, string password)
{
    var keySistema = Registry.LocalMachine.OpenSubKey(NombreLlaveRegistroComercial);
    var lEntrada = keySistema.GetValue("DirectorioBase");
    Directory.SetCurrentDirectory(lEntrada.ToString());
    ComercialSdk.fInicioSesionSDK(usuario, password);
    return ComercialSdk.fSetNombrePAQ(NombrePaqComercial);
}
```
# Iniciar SDK Adminpaq
```csharp
private const string NombreLlaveRegistroAdminpaq = @"SOFTWARE\\Computación en Acción, SA CV\\AdminPAQ";
private const string NombrePaqAdminpaq = "AdminPAQ";

public int InicializarSDKAdminpaq()
{
    var keySistema = Registry.LocalMachine.OpenSubKey(NombreLlaveRegistroAdminpaq);
    var lEntrada = keySistema.GetValue("DirectorioBase");
    Directory.SetCurrentDirectory(lEntrada.ToString());
    return AdminpaqSdk.fSetNombrePAQ(NombrePaqAdminpaq);
}
```
# Iniciar SDK Factura Electronica
```csharp
private const string NombreLlaveRegistroFacturaElectronica = @"SOFTWARE\\Computación en Acción, SA CV\\CONTPAQ I Facturacion";
private const string NombrePaqFacturaElectronica = "CONTPAQ I Facturacion";

public int InicializarSDKFacturaElectronica()
{
    var keySistema = Registry.LocalMachine.OpenSubKey(NombreLlaveRegistroFacturaElectronica);
    var lEntrada = keySistema.GetValue("DirectorioBase");
    Directory.SetCurrentDirectory(lEntrada.ToString());
    return AdminpaqSdk.fSetNombrePAQ(NombrePaqFacturaElectronica);
}
```