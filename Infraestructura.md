# Flujo De Trabajo

En todos los desarrollos donde se consuma el SDK el flujo de trabajo siempre sera el siguiente:
1. **Inicializar el SDK.** Se debe inicializar la conexión al SDK al inicio de cada proceso.
1. **Abrir empresa.** Se deberá asignar la empresa con la que se va a trabajar. Solamente se puede trabajar con una empresa a la vez.
1. **_Correr tus procesos (crear documentos, catálogos, etc..)_**
1. **Analizar y resolver errores.**
1. **Cerrar empresa.** Se debe cerrar la empresa antes de finalizar el SDK o si se quiere trabajar con una empresa diferente.
1. **Terminar el SDK.** Se debe terminar la conexión al SDK para liberar los recursos utilizados por el SDK.

# Declaraciones de funciones
El SDK de CONTPAQi Comercial esta desarrollado en C++ y todas sus funciones se encuentran en el archivo **MGWServicios.dll**.

Puedes encontrar la mayoría del listado de las funciones disponibles en el manual del SDK en [documentos de CONTPAQi](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial/tree/master/docs). Lamentablemente el manual no tiene todas las funciones disponibles y en algunos casos la documentación de la declaración está incompleta o incorrecta.

Para poder consumir el SDK debemos importar el archivo **MGWServicios.dll** y declarar correctamente las funciones para poder invocarlas dentro de nuestra aplicación. Para hacer esto hacemos uso del atributo **DllImport**. 

Ejemplo de cómo declarar las funciones:

```csharp
[DllImport("MGWServicios.dll", EntryPoint = "fSetNombrePAQ")]
public static extern int fSetNombrePAQ(string aSistema);

[DllImport("MGWServicios.dll", EntryPoint = "fAbreEmpresa")]
public static extern int fAbreEmpresa(string aDirectorioEmpresa);

[DllImport("MGWServicios.dll", EntryPoint = "fCierraEmpresa")]
public static extern void fCierraEmpresa();

[DllImport("MGWServicios.dll", EntryPoint = "fTerminaSDK")]
public static extern void fTerminaSDK();

[DllImport("MGWServicios.dll", EntryPoint = "fError")]
public static extern void fError(int aNumError, StringBuilder aMensaje, int aLen);
```

_Para los sistemas Factura Electronica y Adminpaq las funciones se declaran con el archivo **MGW_SDK.dll**._

**Puedes encontrar las declaraciones de todas las funciones en la clase [ComercialSdk.cs](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial/blob/master/src/ARSoftware.Contpaqi.Comercial.Sdk/ComercialSdk.cs).**

# Manejo De Errores
Como se podrán dar cuenta, muchas de las funciones del SDK regresan un resultado de tipo `int`. Este resultado representa si la operación fue exitosa. El valor `0` representa un resultado exitoso. Cualquier otro valor representa un código de error. Es importante saber cómo leer el mensaje de error de cada código para poder tener una mejor idea de cómo resolverlo.

Para leer el mensaje de error de un código se utiliza la función `fError`. Aqui un ejemplo de su declaracion y un metodo de ayuda:
```csharp
[DllImport("MGWServicios.dll", EntryPoint = "fError")]
public static extern void fError(int aNumError, StringBuilder aMensaje, int aLen);

public string LeeMensajeError(int numeroError)
{
    var mensajeError = new StringBuilder(512);
    fError(numeroError, mensajeError, 512);
    return mensajeError.ToString();
}

// Trata de abrir una empresa con una ruta incorrecta donde la función regresara un código de error
public void AbrirEmpresaYMostrarMensajeError(string rutaIncorrecta)
{
    var sdkResult = fAbreEmpresa(rutaIncorrecta);
    if (sdkResult != 0)
    {
        var mensajeError = LeeMensajeError(sdkResult);
        MessageBox.Show(mensajeError);
    }
}
```

# Estructuras De Datos
El SDK nos proporciona diferentes estructuras de datos o clases que podemos utilizar para crear y modificar catálogos y documentos. Estas clases, como las funciones, tienen que ser declaradas correctamente en nuestra aplicación para poder hacer uso de ellas. Puedes encontrar las estructuras disponibles utilizadas por el SDK en el manual del SDK en los [documentos de CONTPAQi](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial/tree/master/docs).

Por ejemplo, la declaración de la estructura de un documento es la siguiente:

```csharp
[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Ansi, Pack = 4)]
public struct tDocumento
{
    public double aFolio;
    public int aNumMoneda;
    public double aTipoCambio;
    public double aImporte;
    public double aDescuentoDoc1;
    public double aDescuentoDoc2;
    public int aSistemaOrigen;

    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = SdkConstantes.kLongCodigo)]
    public string aCodConcepto;

    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = SdkConstantes.kLongSerie)]
    public string aSerie;

    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = SdkConstantes.kLongFecha)]
    public string aFecha;

    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = SdkConstantes.kLongCodigo)]
    public string aCodigoCteProv;

    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = SdkConstantes.kLongCodigo)]
    public string aCodigoAgente;

    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = SdkConstantes.kLongReferencia)]
    public string aReferencia;

    public int aAfecta;
    public double aGasto1;
    public double aGasto2;
    public double aGasto3;
}
```

**Puedes encontrar las declaraciones de todas las estructuras en el folder [DatosAbstractos](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial/tree/master/src/ARSoftware.Contpaqi.Comercial.Sdk/DatosAbstractos)**

# Proyecto NuGet
Declarar todas las funciones y clases disponibles en el SDK puede ser una tarea compleja. Hay la posibilidad de equivocarse en la declaración de los nombres de las funciones o de equivocarse en los tipos y numero de los parámetros requeridos.

Para no tener que preocuparse de esta tarea tengo disponible en este repositorio el proyecto [ARSoftware.Contpaqi.Comercial.Sdk](https://github.com/AndresRamos/ARSoftware.Contpaqi.Comercial/tree/master/src/ARSoftware.Contpaqi.Comercial.Sdk) que contiene todas las funciones y clases disponibles por el SDK ya declaradas correctamente.

Este proyecto está listo para consumirse en tus desarrollos y puedes instalarlo utilizando [NuGet](https://www.nuget.org/packages/ARSoftware.Contpaqi.Comercial.Sdk/).

## Instalar librería utilizando [NuGet](https://www.nuget.org/packages/ARSoftware.Contpaqi.Comercial.Sdk/)

Package Manager: 
```
NuGet\Install-Package ARSoftware.Contpaqi.Comercial.Sdk
```

.NET CLI: 
```
dotnet add package ARSoftware.Contpaqi.Comercial.Sdk
```

Package Reference: 
```
<PackageReference Include="ARSoftware.Contpaqi.Comercial.Sdk"/>
```