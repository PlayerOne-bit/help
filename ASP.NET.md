# ASP.NET Core (Empty) + PostgreSQL Cheat Sheet

**Stack:** .NET 10 (LTS) · Controllers · EF Core · pgAdmin 4 (local) · Neon (cloud DB) · Render (hosting)

Examples use a project named `MyApi` and a `Product` resource.

---

## 1. Setup

```bash
dotnet new web -n MyApi -f net10.0      # "ASP.NET Core Empty" template
cd MyApi
dotnet new gitignore

dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL --version "10.*"
dotnet add package Microsoft.EntityFrameworkCore.Design --version "10.*"
dotnet tool install --global dotnet-ef --version "10.*"
```

`10.*` keeps the packages on the same major version as .NET 10.

### Folder structure

```
MyApi/
├── Controllers/ProductsController.cs
├── Data/AppDbContext.cs
├── Dtos/ProductDtos.cs
├── Models/Product.cs
├── Program.cs
├── appsettings.json
└── Dockerfile
```

---

## 2. Program.cs

The Empty template has no controllers, so you add them yourself.

```csharp
using Microsoft.EntityFrameworkCore;
using MyApi.Data;

var builder = WebApplication.CreateBuilder(args);

// Render gives the app a PORT variable. Locally it is not set.
var port = Environment.GetEnvironmentVariable("PORT");
if (port is not null)
    builder.WebHost.UseUrls($"http://0.0.0.0:{port}");

// Services (register BEFORE Build)
builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));

var app = builder.Build();

// Endpoints (AFTER Build)
app.MapGet("/health", () => Results.Ok("healthy"));
app.MapControllers();   // without this, every controller returns 404

app.Run();
```

---

## 3. PostgreSQL (pgAdmin 4)

1. Open pgAdmin 4 and connect to your local server.
2. Right-click **Databases → Create → Database**, then name it `myapi_db`.
3. Store the connection string in **user secrets**, so your password stays out of Git.

```bash
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5432;Database=myapi_db;Username=postgres;Password=YOUR_PASSWORD"
```

---

## 4. Model and DbContext

**Model** = the database table. **DbContext** = the bridge between C# and the database.

```csharp
// Models/Product.cs
namespace MyApi.Models;

public class Product
{
    public int Id { get; set; }                  // "Id" becomes the primary key
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;   // Postgres needs UTC
}
```

```csharp
// Data/AppDbContext.cs
using Microsoft.EntityFrameworkCore;
using MyApi.Models;

namespace MyApi.Data;

public class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
{
    public DbSet<Product> Products => Set<Product>();
}
```

---

## 5. Record DTOs and `[Required]`

A **DTO** (Data Transfer Object) is the shape of data going in or out of your API. It stops clients from setting fields like `Id` or `CreatedAt`. A **record** is a short way to declare one.

```csharp
// Dtos/ProductDtos.cs
using System.ComponentModel.DataAnnotations;

namespace MyApi.Dtos;

// Input: create
public record CreateProductDto(
    [Required, StringLength(100, MinimumLength = 2)] string Name,
    [Required, Range(0.01, 1_000_000)] decimal? Price
);

// Input: update
public record UpdateProductDto(
    [Required, StringLength(100, MinimumLength = 2)] string Name,
    [Required, Range(0.01, 1_000_000)] decimal? Price
);

// Output: response
public record ProductResponseDto(int Id, string Name, decimal Price, DateTime CreatedAt);
```

### Rules to remember

| Rule | Why |
|---|---|
| Write `[Required]`, **not** `[property: Required]` | MVC throws an error for `property:` targets on positional records |
| Use `decimal?`, `int?`, `bool?` with `[Required]` | A non-nullable `decimal` silently becomes `0` when missing |
| `[ApiController]` checks validation for you | Invalid input returns **400** automatically |

### Validation attributes

```csharp
[Required]                          // must be present, not empty
[StringLength(50)]                  // max length
[StringLength(50, MinimumLength=3)] // min and max
[MinLength(8)]  [MaxLength(20)]
[Range(1, 100)]                     // number range
[EmailAddress]
[Phone]
[Url]
[RegularExpression(@"^[A-Z]{3}$")]
[Compare("Password")]               // must match another field
[Required(ErrorMessage = "Name is required.")]
```

### `[Required]` vs `required`

```csharp
public record LoginDto
{
    [Required, EmailAddress]
    public required string Email { get; init; }     // property-style record

    [Required, MinLength(8)]
    public required string Password { get; init; }
}
```

- `[Required]` is **validation** when a request arrives.
- `required` is a **C# rule**: code must set the property when creating the object.

### Record extras

```csharp
var copy = original with { Price = 99 };   // copy and change one value
```

---

## 6. Controllers Cheat Sheet

### Skeleton

```csharp
[ApiController]                  // auto validation and binding
[Route("api/[controller]")]      // ProductsController -> /api/products
public class ProductsController : ControllerBase   // ControllerBase = API, no views
{
}
```

### Full CRUD controller

```csharp
// Controllers/ProductsController.cs
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;
using MyApi.Data;
using MyApi.Dtos;
using MyApi.Models;

namespace MyApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController(AppDbContext db) : ControllerBase
{
    // GET /api/products?search=pen
    [HttpGet]
    public async Task<ActionResult<List<ProductResponseDto>>> GetAll([FromQuery] string? search)
    {
        var query = db.Products.AsNoTracking();

        if (!string.IsNullOrWhiteSpace(search))
            query = query.Where(p => EF.Functions.ILike(p.Name, $"%{search}%"));

        return await query
            .OrderBy(p => p.Id)
            .Select(p => new ProductResponseDto(p.Id, p.Name, p.Price, p.CreatedAt))
            .ToListAsync();
    }

    // GET /api/products/5
    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductResponseDto>> GetById(int id)
    {
        var p = await db.Products.FindAsync(id);
        if (p is null) return NotFound();

        return ToDto(p);
    }

    // POST /api/products
    [HttpPost]
    public async Task<ActionResult<ProductResponseDto>> Create(CreateProductDto dto)
    {
        var product = new Product { Name = dto.Name, Price = dto.Price!.Value };
        db.Products.Add(product);
        await db.SaveChangesAsync();

        return CreatedAtAction(nameof(GetById), new { id = product.Id }, ToDto(product));
    }

    // PUT /api/products/5
    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, UpdateProductDto dto)
    {
        var p = await db.Products.FindAsync(id);
        if (p is null) return NotFound();

        p.Name = dto.Name;
        p.Price = dto.Price!.Value;
        await db.SaveChangesAsync();

        return NoContent();
    }

    // DELETE /api/products/5
    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var p = await db.Products.FindAsync(id);
        if (p is null) return NotFound();

        db.Products.Remove(p);
        await db.SaveChangesAsync();

        return NoContent();
    }

    private static ProductResponseDto ToDto(Product p) =>
        new(p.Id, p.Name, p.Price, p.CreatedAt);
}
```

### Return types

| Method | Status | Use when |
|---|---|---|
| `Ok(data)` | 200 | Success with data |
| `CreatedAtAction(...)` | 201 | New item created |
| `NoContent()` | 204 | Success, nothing to return |
| `BadRequest(msg)` | 400 | Invalid request |
| `Unauthorized()` | 401 | Not logged in |
| `Forbid()` | 403 | Logged in but not allowed (needs authentication set up) |
| `NotFound()` | 404 | Item does not exist |
| `Conflict(msg)` | 409 | Duplicate data |
| `StatusCode(500)` | any | Custom code |

- `IActionResult`: returns a status, with any or no data.
- `ActionResult<T>`: returns `T` **or** a status. Prefer this when returning data.

---

## 7. Routes Cheat Sheet

Final URL = `[Route]` on the class + the path on the method.

### HTTP verbs

```csharp
[HttpGet]       // read
[HttpPost]      // create
[HttpPut]       // replace
[HttpPatch]     // partial update
[HttpDelete]    // delete
```

### Route patterns (with `[Route("api/[controller]")]`)

```csharp
[HttpGet]                        // /api/products
[HttpGet("featured")]            // /api/products/featured
[HttpGet("{id}")]                // /api/products/5
[HttpGet("{id:int}/reviews")]    // /api/products/5/reviews
[HttpGet("{categoryId:int}/items/{itemId:int}")]   // two parameters
[HttpGet("page/{page:int?}")]    // optional parameter
[HttpGet("sort/{by=name}")]      // default value
[HttpGet("[action]")]            // uses the method name
[HttpGet("/api/status")]         // leading "/" ignores the class route
```

### Route constraints

| Constraint | Matches |
|---|---|
| `{id:int}` | integers |
| `{id:guid}` | GUIDs |
| `{active:bool}` | true or false |
| `{date:datetime}` | dates |
| `{name:alpha}` | letters only |
| `{id:min(1)}` | 1 or higher |
| `{age:range(18,60)}` | 18 to 60 |
| `{code:length(6)}` | exactly 6 characters |
| `{slug:minlength(3)}` | 3 characters or more |
| `{id:int:min(1)}` | combined |

A URL that fails a constraint returns **404**, not 400.

### Where data comes from

```csharp
[FromRoute] int id                        // /products/5
[FromQuery] string? search                // /products?search=pen
[FromBody] CreateProductDto dto           // JSON body
[FromHeader(Name = "X-Api-Key")] string key
[FromForm] IFormFile file                 // file upload
[FromServices] AppDbContext db            // dependency injection
```

With `[ApiController]`, route values, query values and DTO bodies are detected automatically.

---

## 8. Migrations

A **migration** turns your C# models into database tables.

```bash
dotnet ef migrations add InitialCreate   # create the migration file
dotnet ef database update                # apply it to the database
dotnet ef migrations list
dotnet ef migrations remove              # remove the last unapplied one
```

Run `add` and `update` again every time you change a model (use a new name).

---

## 9. Test Locally

```bash
dotnet run      # check the terminal for your localhost port
```

```http
### MyApi.http  (change the port to yours)
@host = http://localhost:5000

GET {{host}}/api/products

###
POST {{host}}/api/products
Content-Type: application/json

{ "name": "Ballpen", "price": 12.50 }

###
DELETE {{host}}/api/products/1
```

---

## 10. Neon (Cloud PostgreSQL)

1. Sign up at neon.com and create a project (pick a Singapore region if offered, it is close to the Philippines).
2. Click **Connect** and select **.NET** if offered.
3. Convert the string to Npgsql format if you got a `postgresql://` URL.

```
Neon URL:  postgresql://USER:PASSWORD@ep-xxx.aws.neon.tech/neondb?sslmode=require

Npgsql:    Host=ep-xxx.aws.neon.tech;Database=neondb;Username=USER;Password=PASSWORD;SSL Mode=VerifyFull
```

4. Turn **Connection pooling off** to get the direct host (no `-pooler`), then create your tables from your PC:

```bash
dotnet ef database update --connection "Host=ep-xxx.aws.neon.tech;Database=neondb;Username=USER;Password=PASSWORD;SSL Mode=VerifyFull"
```

- **Direct** connection: for migrations.
- **Pooled** (`-pooler`) connection: for the running app.

pgAdmin 4 can also connect to Neon: **Register → Server**, enter the host, username and password, and set SSL mode to **Require**.

---

## 11. Deploy to Render

Render has no native .NET runtime option, so use **Docker**.

### Dockerfile (same folder as `MyApi.csproj`)

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY MyApi.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish MyApi.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "MyApi.dll"]
```

### .dockerignore

```
bin/
obj/
.git/
```

### Push to GitHub

```bash
git init
git add .
git commit -m "Initial API"
git branch -M main
git remote add origin https://github.com/YOUR_NAME/MyApi.git
git push -u origin main
```

### Create the service

1. Render Dashboard → **New → Web Service** → connect your repo.
2. Language: **Docker**. Choose the **Free** instance and a region near your Neon database.
3. Add the environment variable:

| Key | Value |
|---|---|
| `ConnectionStrings__DefaultConnection` | your pooled Neon string in Npgsql format |

The double underscore `__` means `:` in .NET configuration.

4. Set **Health Check Path** to `/health` and deploy.
5. Test `https://your-app.onrender.com/api/products`.

---

## 12. Common Errors

| Problem | Fix |
|---|---|
| All routes give 404 | Add `AddControllers()` and `MapControllers()` |
| `relation "Products" does not exist` | Run `dotnet ef database update` on that database |
| `password authentication failed` | Check username and password |
| Connection string is null on Render | Check the `__` in the variable name |
| `Cannot write DateTime with Kind=...` | Use `DateTime.UtcNow` |
| Render: no open ports detected | Keep the `PORT` code in `Program.cs` |
| First request is very slow | Free services sleep when idle |

---

## Quick Workflow

```
Model → DbContext → DTOs → Controller → Migration → Test → Neon → Render
```