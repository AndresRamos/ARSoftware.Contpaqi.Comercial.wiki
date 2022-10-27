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
/// <summary>
///     Lee los datos del cliente donde el SDK esta posicionado
/// </summary>
/// <returns>Regresa un cliente con los sus datos asignados</returns>
private static ClienteSdk LeerDatosCliente()
{
    // Declarar variables a leer de la base de datos
    var idBd = new StringBuilder(3000);
    var codigoBd = new StringBuilder(3000);
    var razonSocialBd = new StringBuilder(3000);
    var rfcBd = new StringBuilder(3000);

    // Leer los datos de cliente donde el SDK esta posicionado
    ComercialSdk.fLeeDatoCteProv("CIDCLIENTEPROVEEDOR", idBd, 3000).TirarSiEsError();
    ComercialSdk.fLeeDatoCteProv("CCODIGOCLIENTE", codigoBd, 3000).TirarSiEsError();
    ComercialSdk.fLeeDatoCteProv("CRAZONSOCIAL", razonSocialBd, 3000).TirarSiEsError();
    ComercialSdk.fLeeDatoCteProv("CRFC", rfcBd, 3000).TirarSiEsError();

    // Instanciar un cliente y asignar los datos leeidos
    return new ClienteSdk
    {
        Id = int.Parse(idBd.ToString()),
        Codigo = codigoBd.ToString(),
        RazonSocial = razonSocialBd.ToString(),
        Rfc = rfcBd.ToString()
    };
}
```

## Buscar cliente por id
```csharp
/// <summary>
///     Buscar un cliente por id
/// </summary>
/// <param name="clienteId">El id del cliente a buscr</param>
/// <returns>El cliente a buscar</returns>
private static ClienteSdk BuscarClientePorId(int clienteId)
{
    // Buscar el cliente por ID
    // Si el cliente existe el SDK se posiciona en el registro
    ComercialSdk.fBuscaIdCteProv(clienteId).TirarSiEsError();

    // Leer los datos del cliente donde el SDK esta posicionado
    return LeerDatosCliente();
}
```

## Buscar cliente por código
```csharp
 /// <summary>
 ///     Buscar un cliente por codigo
 /// </summary>
 /// <param name="clienteCodigo">El codigo del cliente a buscar</param>
 /// <returns>El cliente a buscar</returns>
 public static ClienteSdk BuscarClientePorCodigo(string clienteCodigo)
 {
     // Buscar el cliente por codigo
     // Si el cliente existe el SDK se posiciona en el registro
     ComercialSdk.fBuscaCteProv(clienteCodigo).TirarSiEsError();

     // Leer los datos del cliente donde el SDK esta posicionado
     return LeerDatosCliente();
 }
```

## Buscar todos los clientes
```csharp
/// <summary>
///     Busca todos los clientes.
/// </summary>
/// <returns>La lista de clientes.</returns>
public static List<ClienteSdk> BuscarClientes()
{
    var clientesList = new List<ClienteSdk>();

    // Posicionarse en el primer registro
    int resultado = ComercialSdk.fPosPrimerCteProv();
    if (resultado == SdkConstantes.CodigoExito)
    {
        // Leer los datos del cliente donde el SDK esta posicionado
        clientesList.Add(LeerDatosCliente());
    }
    else
        return clientesList;

    // Posicionarse en el siguiente registro mientra sea posible
    while (ComercialSdk.fPosSiguienteCteProv() == SdkConstantes.CodigoExito)
    {
        // Leer los datos del cliente donde el SDK esta posicionado
        clientesList.Add(LeerDatosCliente());

        // Checar si el indice esta posicionado en el ultimo y salir del loop si es asi
        if (ComercialSdk.fPosEOFCteProv() == 1)
            break;
    }

    return clientesList;
}
```

# Crear cliente
```csharp
/// <summary>
///     Crear un nuevo cliente
/// </summary>
/// <param name="cliente">Cliente del cual se asignaran los datos</param>
/// <returns>El id del cliente creado</returns>
public static int CrearCliente(ClienteSdk cliente)
{
    // Instanciar un cliente con la estructura tCteProv
    var clienteNuevo = new tCteProv
    {
        cCodigoCliente = cliente.Codigo,
        cRazonSocial = cliente.RazonSocial,
        cRFC = cliente.Rfc,
        cFechaAlta = DateTime.Today.ToString("MM/dd/yyyy"),
        cEstatus = 1
    };

    // Declarar una variable donde se asignara el id del nuevo cliente
    var clienteId = 0;

    // Crear cliente nuevo
    ComercialSdk.fAltaCteProv(ref clienteId, ref clienteNuevo).TirarSiEsError();

    // Regresar el id del nuevo cliente
    return clienteId;
}
```
# Actualizar cliente
```csharp
/// <summary>
///     Actualiza un cliente
/// </summary>
/// <param name="cliente">Cliente del que se asignaran los datos a modificar</param>
public static void ActualizarCliente(ClienteSdk cliente)
{
    // Buscar el cliente por codigo
    // Si el cliente existe el SDK se posiciona en el registro
    ComercialSdk.fBuscaCteProv(cliente.Codigo).TirarSiEsError();

    // Activar el modo de edicion
    ComercialSdk.fEditaCteProv().TirarSiEsError();

    // Actualizar los campos del registro
    ComercialSdk.fSetDatoCteProv("CCODIGOCLIENTE", cliente.Codigo).TirarSiEsError();
    ComercialSdk.fSetDatoCteProv("CRAZONSOCIAL", cliente.RazonSocial).TirarSiEsError();
    ComercialSdk.fSetDatoCteProv("CRFC", cliente.Rfc).TirarSiEsError();

    // Guardar los cambios realizados al registro
    ComercialSdk.fGuardaCteProv().TirarSiEsError();
}
```
# Eliminar cliente
```csharp
/// <summary>
///     Elimina un cliente
/// </summary>
/// <param name="cliente">El cliente a eliminar</param>
public static void EliminarCliente(ClienteSdk cliente)
{
    // Buscar el cliente por codigo
    // Si el cliente existe el SDK se posiciona en el registro
    ComercialSdk.fBuscaCteProv(cliente.Codigo).TirarSiEsError();

    // Borrar el cliente
    ComercialSdk.fBorraCteProv().TirarSiEsError();
}
```