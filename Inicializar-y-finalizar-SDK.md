# Inicializar el SDK
Siempre que queramos trabajar con el SDK lo primero que debemos hacer es iniciar el SDK. 

Hay tres maneras de iniciar el SDK:
* Sin parámetros (el usuario ingresara sus credenciales)
* Con parámetros
* Con parámetros Contabilidad

## Constantes
Para iniciar el SDK se necesitan saber dos datos: La ruta donde se encuentra el SDK y el nombre del sistema con el que se va a trabajar.

En el siguiente ejemplo se muestras las dos constantes a utilizar:
```csharp
public const string NombreLlaveRegistroComercial = @"SOFTWARE\\Computación en Acción, SA CV\\CONTPAQ I COMERCIAL";
public const string NombrePaqComercial = "CONTPAQ I COMERCIAL";
```
* `NombreLlaveRegistroComercial` es la llave del Registry en Windows que utilizaremos para encontrar la ruta donde se encuentra el SDK
* `NombrePaqComercial` es el nombre del sistema que se pasa como parametron en la función `fSetNombrePAQ`

## Asignar directorio donde se encuentra el SDK
Para que nuestra aplicación pueda encontrar y cargar el archivo del SDK necesitamos especificarle la ruta donde se encuentra el SDK.
En el siguiente ejemplo, hacemos uso de la función `GetDirectorioBaseFromRegistry` que se encarga de buscar la ruta del directorio donde se encuentra el SDK. Posteriormente hacemos uso de la función `SetCurrentDirectory` que asigna la ruta del directorio donde se encuentra el SDK en la ruta de búsqueda para que nuestra aplicación pueda encontrar el archivo del SDK.
```csharp
public static string GetDirectorioBaseFromRegistry(string nombreLlaveRegistro)
{
    RegistryKey registryKey = RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, RegistryView.Registry32);
    RegistryKey keySistema = registryKey.OpenSubKey(nombreLlaveRegistro, false);
    if (keySistema is null)
    {
        throw new ContpaqiSdkException(null, $"No se encontro la llave del registro {nombreLlaveRegistro}");
    }
    object directorioBaseKey = keySistema.GetValue("DirectorioBase");
    if (directorioBaseKey is null)
    {
        throw new ContpaqiSdkException(null, $"No se encontro el valor del DirectorioBase del registro {nombreLlaveRegistro}");
    }
    return directorioBaseKey.ToString();
}

private void SetCurrentDirectory()
{
    string lEntrada = RegistryHelper.GetDirectorioBaseFromRegistry(NombreLlaveRegistro);
    Directory.SetCurrentDirectory(lEntrada);
}
```

## Inicializar SDK
Para iniciar el SDK hacemos uso de la función `fSetNombrePAQ`. Esta función iniciará la conexión con el sistema y mostrará una ventana de autenticación donde el usuario podrá ingresar su nombre de usuario y contraseña.

La función `fSetNombrePAQ` retorna `0` si la operación fue exitosa. En caso de no poder establecer una conexión al SDK o que las credenciales ingresadas por el usuario no sean validas, el valor de retorno sera un código de error.

```csharp
public int InicializarSDK()
{
    SetCurrentDirectory();
    return ComercialSdk.fSetNombrePAQ(NombrePaq);
}
```

## Inicializar SDK Con Parámetros

Si queremos iniciar el SDK y pasarle programáticamente el nombre de usuario y contraseña para que no se requiera que un usuario las ingrese manualmente, podemos hacerlo haciendo uso de la función `fInicioSesionSDK`, que toma como parámetros el nombre de usuario y contraseña, antes de llamar la función `fSetNombrePAQ`.

Si las credenciales pasadas como parámetros en la función `fInicioSesionSDK` son correctos y se inicializa el SDK el valor de retorno sera `0`. De lo contrario el valor de retorno sera un código de error.
```csharp
public int InicializarSDK(string usuario, string password)
{
    SetCurrentDirectory();
    ComercialSdk.fInicioSesionSDK(usuario, password);
    return ComercialSdk.fSetNombrePAQ(NombrePaq);
}
```

## Inicializar SDK Con Parámetros Contabilidad

Hay empresas que tienen interface con el sistema de CONTPAQi Contabilidad. Al momento de abrir la empresa el SDK mostrara una ventana de autenticación donde el usuario deberá ingresar el nombre de usuario y contraseña del sistema de CONTPAQi Contabilidad. Si estamos desarrollando sistemas automatizados sin intervención de un usuario, esto puede ser un inconveniente.

Para inicializar el SDK y que al momento de abrir la empresa no se muestre la ventana de autenticación se hace uso de la función `fInicioSesionSDKCONTPAQi`, que toma como parámetros en nombre de usuario y contraseña del sistema de Contabilidad, después de inicializar el SDK.
```csharp
public int InicializarSDK(string usuario, string password, string usuarioContabilidad, string passwordContabilidad)
{
    int sdkResult = InicializarSDK(usuario, password);
    ComercialSdk.fInicioSesionSDKCONTPAQi(usuarioContabilidad, passwordContabilidad);
    return sdkResult;
}
```

# Terminar el SDK

Al terminar de utilizar el SDK es necesario siempre terminar la conexión con el SDK para liberar todos los recursos que el SDK haya utilizado. 
Para terminar el SDK hacemos uso de la función `fTerminaSDK`.

```csharp
public void TerminarSdk()
{
    ComercialSdk.fTerminaSDK();
}
```

# Abrir empresa

Después de inicializar el SDK el siguiente paso es abrir la empresa con la que vamos a trabajar. Para abrir una empresa hacemos uso de la función `fAbreEmpresa` que toma como parámetro la ruta del directorio donde se encuentra la empresa.

```csharp
public void AbrirEmpresa(string rutaEmpresa)
{
    return ComercialSdk.fAbreEmpresa(rutaEmpresa);
}
```

# Cerrar empresa
Después de haber trabajado con el SDK y antes de terminar el SDK es necesario cerrar la empresa abierta. Para cerrar la empresa hacemos uso de la función `fCierraEmpresa`.

```csharp
public void CerrarEmpresa()
{
    ComercialSdk.fCierraEmpresa();
}
```