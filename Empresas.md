# Buscar empresas

## Modelos

Para consultas el proyecto incluye los siguientes modelos:
* `Empresas` - Modelo del esquema completo de la tabla de empresas en la base de datos.
* `EmpresaDto` - Modelo con las propiedades mas comunes de una empresa.

## Repositorios

Para consultar el catalogo de empresas puedes utilizar los repositorios de empresas que implementan la interfaz `IEmpresaRepository<T>`.

```csharp
/// <summary>
///     Interfaz de repositorio que define métodos para consultar empresas.
/// </summary>
/// <typeparam name="T">
///     El tipo de empresa utilizado por el repositorio.
/// </typeparam>
public interface IEmpresaRepository<T> where T : class, new()
{
    /// <summary>
    ///     Busca una empresa por su nombre.
    /// </summary>
    /// <param name="nombreEmpresa">
    ///     Nombre de la empresa a buscar.
    /// </param>
    /// <returns>
    ///     Una empresa, o <see langword="null" /> si no existe una empresa con el nombre proporcionado.
    /// </returns>
    T? BuscarPorNombre(string nombreEmpresa);

    /// <summary>
    ///     Busca todas las empresas.
    /// </summary>
    /// <returns>
    ///     Lista de empresas.
    /// </returns>
    List<T> TraerTodo();
}
```

Los repositorios disponibles para SDK son:
* `EmpresaSdkRepository` - Implementa `IEmpresaRepository<Empresas>`

Los repositorios disponibles para SQL son:
* `EmpresaSqlRepository` - Implementa `IEmpresaRepository<Empresas>`
* `EmpresaSqlRepository<T>` - Implementa `IEmpresaRepository<T>`

Los repositorios genericos de SQL utilizan AutoMapper para proyectar el modelo de SQL `Empresas` al tipo del parametro `T` por lo que debes crear una configuracion de mapeo con AutoMapper para que funcione. El poyecto ya incluye una configuracion de mapeo para `EmpresaDto`.

## Dependency Injection

```csharp
public sealed class BuscarEmpresasConRepositorio
{
    private readonly IEmpresaRepository<Empresas> _empresaRepository;
    // private readonly IEmpresaRepository<EmpresaDto> _empresaRepository;
    // private readonly IEmpresaRepository<TuModelo> _empresaRepository;

    public BuscarEmpresasConRepositorio(IEmpresaRepository<Empresas> empresaRepository)
    {
        _empresaRepository = empresaRepository;
    }
}
```

## Buscar Por Nombre
```csharp
public void BuscarPorNombre()
{
    var nombreEmpresa = "EMPRESA PRUEBA";

    Empresas? empresa = _empresaRepository.BuscarPorNombre(nombreEmpresa);

    _logger.LogInformation("{@Empresa}", empresa);
}
```

## Traer Todo
```csharp
 public void TraerTodo()
 {
     List<Empresas> empresas = _empresaRepository.TraerTodo();

     _logger.LogInformation("{@Empresas}", empresas);
 }
```