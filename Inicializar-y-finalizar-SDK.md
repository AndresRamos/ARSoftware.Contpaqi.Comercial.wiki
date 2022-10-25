# Inicializar el SDK
Lo primero que debemos hacer para trabajar con el SDK es iniciarlo.

Existen tres maneras de iniciar el SDK:
* Sin parámetros
* Con parámetros
* Con parámetros de CONTPAQi Contabilidad

Flujo de trabajo:
1. Establecer el directorio de trabajo actual de la aplicación en el directorio donde se encuentra el SDK
1. Autenticarse con el sistema
1. Iniciar el SDK

## Establecer el directorio de trabajo actual
Para que nuestra aplicación pueda encontrar y cargar el archivo del SDK y así poder inicializarlo debemos primero establecer el directorio de trabajo actual de la aplicación en la ruta donde se encuentra el SDK. Hacemos esto invocando la función [Directory.SetCurrentDirectory](https://learn.microsoft.com/en-us/dotnet/api/system.io.directory.setcurrentdirectory).

Normalmente, si instalamos el sistema de CONTPAQi Comercial en una computadora x86 (32 bits), la ruta del archivo del SDK es _"C:\Program Files\Compac\COMERCIAL\MGWServicios.dll"_. 

Ejemplo: 
```csharp
Directory.SetCurrentDirectory(@"C:\Program Files\Compac\COMERCIAL")
```

¿Por qué no debemos utilizar siempre esta ruta?
* El sistema puede estar instalado en una computadora x64 (64 bits)
* El sistema puede estar instalado en una ruta diferente a la convención, como, por ejemplo, en el disco "D:".

En mi caso, que tengo instalado el sistema en una computadora x64, la ruta seria _"C:\Program Files (x86)\Compac\COMERCIAL\MGWServicios.dll"_. 

Ejemplo: 
```csharp
Directory.SetCurrentDirectory(@"C:\Program Files (x86)\Compac\COMERCIAL)
```

CONTPAQi Comercial guarda la ruta a la carpeta donde se encuentra el SDK en el Windows Registry. Si queremos asignar la ruta de trabajo correctamente podemos ir y buscar esta ruta en `"SOFTWARE\\Computación en Acción, SA CV\\CONTPAQ I COMERCIAL"` y leer el valor del dato `DirectorioBase`.

Ejemplo de cómo establecer el directorio de trabajo actual:
```csharp
private const string NombreLlaveRegistroComercial = @"SOFTWARE\\Computación en Acción, SA CV\\CONTPAQ I COMERCIAL";

private static void SetCurrentDirectory()
{
    string lEntrada = GetDirectorioBaseFromRegistry(NombreLlaveRegistroComercial);
    Directory.SetCurrentDirectory(lEntrada);
}

private static string GetDirectorioBaseFromRegistry(string nombreLlaveRegistro)
{
    RegistryKey registryKey = RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, RegistryView.Registry32);
    RegistryKey keySistema = registryKey.OpenSubKey(nombreLlaveRegistro, false);

    if (keySistema is null)
        throw new Exception($"No se encontro la llave del registro {nombreLlaveRegistro}");

    object directorioBaseKey = keySistema.GetValue("DirectorioBase");

    if (directorioBaseKey is null)
        throw new Exception($"No se encontro el valor del DirectorioBase del registro {nombreLlaveRegistro}");

    return directorioBaseKey.ToString();
}
```

Constantes:
* `NombreLlaveRegistroComercial` - Llave del Registry en Windows que utilizaremos para encontrar la ruta donde se encuentra el SDK.

Funciones:
* `GetDirectorioBaseFromRegistry` - Busca la llave del registro con nombre `NombreLlaveRegistroComercial` y regresa la ruta del directorio donde se encuentra el SDK.
* `SetCurrentDirectory` - Establece el directorio de trabajo actual de la aplicacion en la ruta donde se encuentra el SDK para poder encontrar el archivo del SDK.

## Inicializar SDK
Para iniciar el SDK hacemos uso de la función `fSetNombrePAQ`. Esta función iniciará la conexión con el sistema y mostrará una ventana de autenticación donde el usuario podrá ingresar su nombre de usuario y contraseña.

La función `fSetNombrePAQ` retorna `0` si la operación fue exitosa. En caso de no poder establecer una conexión al SDK o que las credenciales ingresadas por el usuario no sean validas, el valor de retorno sera un código de error.

```csharp
public static int InicializarSdk()
{
    SetCurrentDirectory();
    return ComercialSdk.fSetNombrePAQ(NombrePaqComercial);
}
```

## Inicializar SDK Con Parámetros

Si queremos iniciar el SDK y pasarle programáticamente el nombre de usuario y contraseña para que no se requiera que un usuario las ingrese manualmente, podemos hacerlo haciendo uso de la función `fInicioSesionSDK`, que toma como parámetros el nombre de usuario y contraseña, antes de llamar la función `fSetNombrePAQ`.

Si las credenciales pasadas como parámetros en la función `fInicioSesionSDK` son correctos y se inicializa el SDK el valor de retorno sera `0`. De lo contrario el valor de retorno sera un código de error.
```csharp
public static int InicializarSdk(string usuario, string password)
{
    SetCurrentDirectory();
    ComercialSdk.fInicioSesionSDK(usuario, password);
    return ComercialSdk.fSetNombrePAQ(NombrePaqComercial);
}
```

## Inicializar SDK Con Parámetros Contabilidad

Hay empresas que tienen interface con el sistema de CONTPAQi Contabilidad. Al momento de abrir la empresa el SDK mostrara una ventana de autenticación donde el usuario deberá ingresar el nombre de usuario y contraseña del sistema de CONTPAQi Contabilidad. Si estamos desarrollando sistemas automatizados sin intervención de un usuario, esto puede ser un inconveniente.

Para inicializar el SDK y que al momento de abrir la empresa no se muestre la ventana de autenticación se hace uso de la función `fInicioSesionSDKCONTPAQi`, que toma como parámetros el nombre de usuario y contraseña del sistema de Contabilidad después de inicializar el SDK.
```csharp
public static int InicializarSdk(string usuario, string password, string usuarioContabilidad, string passwordContabilidad)
{
    int sdkResult = InicializarSdk(usuario, password);
    if (sdkResult == 0)
    {
        ComercialSdk.fInicioSesionSDKCONTPAQi(usuarioContabilidad, passwordContabilidad);
    }

    return sdkResult;
}
```

# Terminar el SDK

Al terminar de utilizar el SDK es necesario siempre terminar la conexión con el SDK para liberar todos los recursos que el SDK haya utilizado. 
Para terminar el SDK hacemos uso de la función `fTerminaSDK`.

```csharp
public static void TerminarSdk()
{
    ComercialSdk.fTerminaSDK();
}
```

# Abrir empresa

Después de inicializar el SDK el siguiente paso es abrir la empresa con la que vamos a trabajar. Para abrir una empresa hacemos uso de la función `fAbreEmpresa` que toma como parámetro la ruta del directorio donde se encuentra la empresa.

```csharp
public static int AbrirEmpresa(string rutaEmpresa)
{
    return ComercialSdk.fAbreEmpresa(rutaEmpresa);
}
```

# Cerrar empresa
Después de haber trabajado con el SDK y antes de terminar el SDK es necesario cerrar la empresa abierta. Para cerrar la empresa hacemos uso de la función `fCierraEmpresa`.

```csharp
public static void CerrarEmpresa()
{
    ComercialSdk.fCierraEmpresa();
}
```