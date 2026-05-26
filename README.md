# CommandMigrationsEntityFramework
Comandos utiles para migraciones en dotnet entity framework


# Entity Framework Core - Comandos de Migraciones

Referencia rápida de los comandos más útiles para gestionar migraciones con `dotnet ef`.

---

## Requisitos previos

```bash
dotnet tool install --global dotnet-ef
```

Verificar instalación:

```bash
dotnet ef --version
```

---

## Listar migraciones

Muestra todas las migraciones existentes y su estado (aplicadas o pendientes).

```bash
dotnet ef migrations list
```

---

## Agregar una migración

Crea una nueva migración con el nombre especificado.

```bash
dotnet ef migrations add [nombreMigracion]
```

**Ejemplo:**

```bash
dotnet ef migrations add [nombreMigracion]
```

---

## Aplicar migraciones (Update)

Aplica **todas** las migraciones pendientes a la base de datos, en orden cronológico de creación.

```bash
dotnet ef database update
```

> Si no se especifica ningún parámetro, EF Core compara las migraciones existentes en el proyecto contra la tabla `__EFMigrationsHistory` de la base de datos y aplica **todas las que aún no han sido ejecutadas**. Si no hay migraciones pendientes, el comando no realiza ningún cambio.

Aplicar hasta una migración específica:

```bash
dotnet ef database update [nombreMigracion]
```

**Ejemplo:**

```bash
dotnet ef database update AddTestMigrationRecord
```

---

## Eliminar la última migración

Elimina la migración más reciente (solo si **no** ha sido aplicada a la base de datos).

```bash
dotnet ef migrations remove
```

---

## Generar scripts SQL

### Script de avance (forward)

Genera un script SQL para aplicar cambios entre dos migraciones.

```bash
dotnet ef migrations script [MigracionOrigen] [MigracionDestino] --idempotent -o [rutaSalida]
```

**Ejemplo:**

```bash
dotnet ef migrations script InitialCreate AddTestMigrationRecord --idempotent -o artifacts/db/scripts/preprod/2026-05-20_forward_AddTestMigrationRecord.sql
```

> **Rango aplicado:** `[MigracionOrigen]` es **exclusiva** (no se incluye en el script), `[MigracionDestino]` es **inclusiva**.
> En el ejemplo, el script contiene únicamente los cambios de las migraciones **posteriores a** `InitialCreate` hasta `AddTestMigrationRecord` inclusive.
>
> `--idempotent` genera un script que verifica si cada migración ya fue aplicada antes de ejecutarla, útil para entornos donde el estado puede variar.

---

### Script de rollback

Genera un script SQL para **revertir** cambios de una migración a una anterior.

```bash
dotnet ef migrations script [MigracionReciente] [MigracionDestino] -o [rutaSalida]
```

**Ejemplo:**

```bash
dotnet ef migrations script AddTestMigrationRecord InitialCreate -o artifacts/db/releases/preprod/2026-05-20_rollback_AddTestMigrationRecord.sql
```

> **Rango deshecho:** se revierten todas las migraciones desde `[MigracionReciente]` **inclusive** hacia atrás, hasta dejar la base de datos en el estado de `[MigracionDestino]` **inclusive** (es decir, `[MigracionDestino]` **no** se deshace, queda intacta).
> En el ejemplo, el script deshace `AddTestMigrationRecord` y cualquier migración intermedia, dejando la base de datos tal como estaba tras aplicar `InitialCreate`.
>
> El orden de los argumentos se **invierte** respecto al script de avance: primero la migración más reciente y luego la de destino.

---

## Convención de nombres para archivos de script

Se recomienda seguir el siguiente patrón para los archivos de salida:

```
artifacts/db/releases/[entorno]/[fecha]_[tipo]_[nombreMigracion].sql
```

| Segmento          | Descripción                              |
|-------------------|------------------------------------------|
| `[entorno]`       | `preprod`, `prod`, `dev`, etc.           |
| `[fecha]`         | Formato `YYYY-MM-DD`                     |
| `[tipo]`          | `forward` para avance, `rollback` para reversión |
| `[nombreMigracion]` | Nombre exacto de la migración          |

**Ejemplos:**

```
artifacts/db/releases/preprod/2026-05-20_forward_AddTestMigrationRecord.sql
artifacts/db/releases/preprod/2026-05-20_rollback_AddTestMigrationRecord.sql
```

---

## Resumen rápido

| Comando | Descripción |
|---|---|
| `migrations list` | Lista todas las migraciones y su estado |
| `migrations add [nombre]` | Crea una nueva migración |
| `database update` | Aplica migraciones pendientes |
| `database update [nombre]` | Aplica/revierte hasta una migración específica |
| `migrations remove` | Elimina la última migración no aplicada |
| `migrations script [A] [B] --idempotent -o [ruta]` | Genera script SQL de avance |
| `migrations script [B] [A] -o [ruta]` | Genera script SQL de rollback |
