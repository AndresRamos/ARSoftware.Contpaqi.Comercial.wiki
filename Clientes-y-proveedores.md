# Buscar clientes

## Modelo
```csharp
/// <summary>
///     Tabla admClientes - Tabla de Clientes y Proveedores
/// </summary>
public class ClienteSdk
{
    /// <summary>
    ///     Campo CIDCLIENTEPROVEEDOR - Identificador del cliente o proveedor.
    /// </summary>
    public int Id { get; set; }

    /// <summary>
    ///     Campo CCODIGOCLIENTE - Código del cliente o proveedor.
    /// </summary>
    public string Codigo { get; set; }

    /// <summary>
    ///     Campo CRAZONSOCIAL - Razón Social del cliente o proveedor.
    /// </summary>
    public string RazonSocial { get; set; }

    /// <summary>
    ///     Campo CRFC - Registro Federal de Contribuyentes del cliente.
    /// </summary>
    public string Rfc { get; set; }
}
```

## Leer datos del cliente
```csharp
private static ClienteSdk LeerDatosCliente()
{
    var idDb = new StringBuilder(3000);
    var codigoDb = new StringBuilder(3000);
    var razonSocialDb = new StringBuilder(3000);
    var rfcDb = new StringBuilder(3000);

    int resultado = ComercialSdk.fLeeDatoCteProv("CIDCLIENTEPROVEEDOR", idDb, 3000);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fLeeDatoCteProv("CCODIGOCLIENTE", codigoDb, 3000);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fLeeDatoCteProv("CRAZONSOCIAL", razonSocialDb, 3000);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fLeeDatoCteProv("CRFC", rfcDb, 3000);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    return new ClienteSdk
    {
        Id = int.Parse(idDb.ToString()),
        Codigo = codigoDb.ToString(),
        RazonSocial = razonSocialDb.ToString(),
        Rfc = rfcDb.ToString()
    };
}
```

## Buscar cliente por id
```csharp
private static ClienteSdk BuscarClientePorId(int id)
{
    return ComercialSdk.fBuscaIdCteProv(id) == 0 ? LeerDatosCliente() : null;
}
```

## Buscar cliente por código
```csharp
public static ClienteSdk BuscarPorCodigo(string codigoCliente)
{
    return ComercialSdk.fBuscaCteProv(codigoCliente) == 0 ? LeerDatosCliente() : null;
}
```

## Buscar todos los clientes
```csharp
public static List<ClienteSdk> BuscarClientes()
{
    var clientes = new List<ClienteSdk>();

    int resultado = ComercialSdk.fPosPrimerCteProv();
    if (resultado == 0)
        clientes.Add(LeerDatosCliente());
    else
        return clientes;

    while (ComercialSdk.fPosSiguienteCteProv() == 0)
    {
        clientes.Add(LeerDatosCliente());
        if (ComercialSdk.fPosEOFCteProv() == 1)
            break;
    }

    return clientes;
}
```

# Crear cliente
```csharp
public static int Crear(tCteProv cliente)
{
    var clienteId = 0;
    int resultado = ComercialSdk.fAltaCteProv(ref clienteId, ref cliente);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));
    return clienteId;
}
```
# Modificar cliente
```csharp
public static void Actualizar(ClienteSdk cliente)
{
    int resultado = ComercialSdk.fBuscaIdCteProv(cliente.Id);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fEditaCteProv();
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fSetDatoCteProv("CCODIGOCLIENTE", cliente.Codigo);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fSetDatoCteProv("CRAZONSOCIAL", cliente.RazonSocial);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fSetDatoCteProv("CRFC", cliente.Rfc);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fGuardaCteProv();
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));
}
```
# Eliminar cliente
```csharp
public static void Eliminar(int id)
{
    int resultado = ComercialSdk.fBuscaIdCteProv(id);
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));

    resultado = ComercialSdk.fBorraCteProv();
    if (resultado != 0)
        throw new Exception(ResultadoSdk.LeerMensajeError(resultado));
}
```