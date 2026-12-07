# Arranque y cierre en local

**App:** Ruta .NET (`src/AppCurso.Web`) — ASP.NET Core + Blazor, .NET 10.

## Requisitos

- .NET SDK 10.0.404 o superior (ver `global.json`). Verificar con:

  ```powershell
  dotnet --version
  ```

- PostgreSQL es **opcional**. Sin cadena de conexión, la app usa EF Core InMemory.

## Arrancar

1. Abrir **PowerShell** o **Windows Terminal**.
2. Ir a la raíz del repositorio:

   ```powershell
   cd "C:\Users\Tamara Vera\Proyectos\app-curso"
   ```

3. Ejecutar:

   ```powershell
   dotnet run --project src/AppCurso.Web --launch-profile http
   ```

4. Esperar el mensaje `Now listening on: http://localhost:5270` y abrir:

   ```text
   http://localhost:5270
   ```

Atajos:

- Si ya estás dentro de `src\AppCurso.Web`:

  ```powershell
  dotnet run --launch-profile http
  ```

- Con HTTPS:

  ```powershell
  dotnet run --project src/AppCurso.Web --launch-profile https
  ```

  Levanta `https://localhost:7092` y `http://localhost:5270`.

## Verificar que está arriba

```powershell
curl.exe -s -o NUL -w "health=%{http_code}`n" http://localhost:5270/health
curl.exe -s -o NUL -w "home=%{http_code}`n"   http://localhost:5270/
```

Esperado: `health=200` y `home=200`. También existe `/health/ready`, que incluye la conexión a PostgreSQL.

## Detener

- Desde la misma terminal: **`Ctrl+C`**.

Si la terminal se cerró o el proceso quedó colgado:

```powershell
Get-NetTCPConnection -LocalPort 5270 -State Listen |
  ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

Verificar que el puerto quedó libre:

```powershell
Get-NetTCPConnection -LocalPort 5270 -State Listen -ErrorAction SilentlyContinue
```

Salida vacía = libre.

## Problemas comunes

| Síntoma | Causa | Solución |
|---|---|---|
| `Failed to bind to address ... address already in use` | Ya hay otra instancia en el 5270 | Cerrar la otra terminal o matar el proceso (ver arriba) |
| Warn: `No hay cadena de conexión a PostgreSQL` | Normal sin base configurada | Ignorar; usa InMemory |
| Warn: `Failed to determine the https port` | Perfil `http` sin puerto https | Inofensivo |

## Base de datos local (opcional)

```powershell
dotnet user-secrets set "ConnectionStrings:Default" `
  "Host=localhost;Port=5432;Database=ruta_dotnet;Username=postgres;Password=postgres" `
  --project src/AppCurso.Web

dotnet ef database update --project src/AppCurso.Web
```

## Otros comandos

```powershell
dotnet restore
dotnet build AppCurso.slnx
dotnet test AppCurso.slnx
dotnet format AppCurso.slnx --verify-no-changes
```
