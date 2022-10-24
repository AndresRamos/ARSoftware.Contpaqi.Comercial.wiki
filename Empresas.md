Actualmente el SDK solo nos permite buscar el listado de empresas dadas de alta en el sistema. No podemos crear ni modificar empresas.

# Modelo
Lo primero que debemos hacer es crear una clase que represente una empresa.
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