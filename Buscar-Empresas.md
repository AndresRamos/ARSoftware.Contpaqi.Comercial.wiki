# Empresa Class
```csharp
public class Empresa
{
    public int Id { get; set; }

    public string Nombre { get; set; }

    public string Ruta { get; set; }
}
```
# Buscar Empesas Ejemplo
```csharp
public List<Empresa> BuscarEmpresas()
{
    var empresas = new List<Empresa>();

    var id = 0;
    var nombre = new StringBuilder(Constantes.kLongNombre);
    var ruta = new StringBuilder(Constantes.kLongRuta);

    var sdkResult = ComercialSdk.fPosPrimerEmpresa(ref id, nombre, ruta);
    if (sdkResult != 0)
    {
        var mensageDelError = new StringBuilder(512);
        ComercialSdk.fError(sdkResult, mensageDelError, 512);
        throw new Exception(mensageDelError.ToString());
    }

    var empresa = new Empresa
    {
        Id = id,
        Nombre = nombre.ToString(),
        Ruta = ruta.ToString()
    };

    empresas.Add(empresa);

    while (ComercialSdk.fPosSiguienteEmpresa(ref id, nombre, ruta) == 0)
    {
        empresa = new Empresa
        {
            Id = id,
            Nombre = nombre.ToString(),
            Ruta = ruta.ToString()
        };

        empresas.Add(empresa);
    }

    return empresas;
}
```