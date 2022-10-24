Para el catálogo de empresas el SDK solo nos permite consultar el listado de empresas dentro del sistema.

# Modelo Ejemplo
Para consultar el listado de empresa primero debemos crear una clase que representa una empresa.
```csharp
public class EmpresaSdk
{
    public int Id { get; set; }
    public string Nombre { get; set; }
    public string Ruta { get; set; }
}
```

# Buscar empresas

Para buscar el listado de empresas hacemos uso de las funciones `fPosPrimerEmpresa` y `fPosSiguienteEmpresa`.

## Buscar todas las empresas
```csharp
public static List<EmpresaSdk> BuscarEmpresas()
{
    var empresasList = new List<EmpresaSdk>();

    var id = 0;
    var nombre = new StringBuilder(SdkConstantes.kLongNombre);
    var ruta = new StringBuilder(SdkConstantes.kLongRuta);

    int sdkResult = ComercialSdk.fPosPrimerEmpresa(ref id, nombre, ruta);
    if (sdkResult != 0)
        return empresasList;

    empresasList.Add(new EmpresaSdk
    {
        Id = id,
        Nombre = nombre.ToString(),
        Ruta = ruta.ToString()
    });

    while (ComercialSdk.fPosSiguienteEmpresa(ref id, nombre, ruta) == 0)
    {
        empresasList.Add(new EmpresaSdk
        {
            Id = id,
            Nombre = nombre.ToString(),
            Ruta = ruta.ToString()
        });
    }

    return empresasList;
}
```