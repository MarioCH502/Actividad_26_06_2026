# Universidad de San Carlos de Guatemala
## Facultad de Ingenieria
### Introduccion a la Programacion y Computacion 2

# Actividad de Laboratorio
## Interoperabilidad y Carga Masiva de Datos

**Nombre:** Mario David Chiguichon Arriola

**Carne:** 202300782

**Fecha:** 26/06/2026

---

# Parte 1. Evaluacion Conceptual y Buenas Practicas

## 1. Tabla comparativa de formatos de intercambio

| Formato | Ventajas | Desventajas |
CSV 
Es ligero, facil de leer y rapido para procesar grandes cantidades de datos. | No soporta estructuras jerarquicas, tipos de datos ni metadatos. |
XML 
Permite representar datos complejos, es auto descriptivo y facilita la interoperabilidad entre sistemas. | Los archivos son mas pesados y su procesamiento consume mas recursos que CSV. 

---

## 2. Diferencia entre Serializacion y Deserializacion

La **serializacion** consiste en convertir un objeto de C# en un formato como JSON para almacenarlo o enviarlo por una red.

La **deserializacion** consiste en convertir un documento JSON nuevamente en un objeto de C#, permitiendo utilizar la informacion dentro de la aplicacion.

Con la libreria **System.Text.Json**, estos procesos se realizan mediante los metodos:

- `JsonSerializer.Serialize()`
- `JsonSerializer.Deserialize()`

---

## 3. Antipatron del Rendimiento "N+1"

El problema **N+1** ocurre cuando se realiza una consulta o una insercion a la base de datos por cada registro leido de un archivo masivo. Esto incrementa considerablemente el tiempo de ejecucin y disminuye el rendimiento del sistema.

La solucion consiste en aplicar la estrategia de **Batching**, almacenando temporalmente todos los registros en una lista y realizando una única insercion mediante `AddRange()` seguida de una sola llamada a `SaveChangesAsync()`, reduciendo asi el numero de accesos a la base de datos.

---

# Parte 2. Implementacion Practica

## Consumo de Endpoints y Deserializacion

```csharp
using System;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;

public class Alumno
{
    public int Id { get; set; }
    public string Nombre { get; set; }
    public string Carrera { get; set; }
}

public class AlumnoService
{
    private readonly HttpClient _httpClient;

    public AlumnoService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<Alumno> ObtenerAlumnoAsync()
    {
        try
        {
            HttpResponseMessage response = await _httpClient.GetAsync("https://api.usac.edu/v1/alumnos");

            response.EnsureSuccessStatusCode();

            string json = await response.Content.ReadAsStringAsync();

            var options = new JsonSerializerOptions
            {
                PropertyNameCaseInsensitive = true
            };

            Alumno alumno = JsonSerializer.Deserialize<Alumno>(json, options);

            return alumno;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
            return null;
        }
    }
}
```

---

## 2. Endpoint para Carga Masiva CSV

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

[ApiController]
[Route("api/[controller]")]
public class AlumnosController : ControllerBase
{
    private readonly AppDbContext _context;

    public AlumnosController(AppDbContext context)
    {
        _context = context;
    }

    [HttpPost("cargar-csv")]
    public async Task<IActionResult> CargarCsv(IFormFile archivo)
    {
        if (archivo == null || archivo.Length == 0)
        {
            return BadRequest("Debe enviar un archivo.");
        }

        var alumnos = new List<Alumno>();

        using var stream = archivo.OpenReadStream();
        using var reader = new StreamReader(stream);

        await reader.ReadLineAsync();

        string linea;

        while ((linea = await reader.ReadLineAsync()) != null)
        {
            var datos = linea.Split(',');

            alumnos.Add(new Alumno
            {
                Id = int.Parse(datos[0]),
                Nombre = datos[1],
                Carrera = datos[2]
            });
        }

        _context.Alumnos.AddRange(alumnos);

        await _context.SaveChangesAsync();

        return Ok("Carga masiva realizada correctamente.");
    }
}
```

---

# Parte 3. Referencia Bibliografica

Facultad de Ingenieria, USAC. (2026). *Sesion 20: Integracion de Datos. Consumo de APIs Externas y Carga Masiva (CSV/XML).* Laboratorio del curso **Introduccion a la Programacion y Computacion 2**. Guatemala.