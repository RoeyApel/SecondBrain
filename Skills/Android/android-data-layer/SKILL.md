---
name: android-data-layer
description: |
  Data layer patterns for Android/KMP - data sources, repositories, DTOs, mappers, Room entities, Ktor HttpClient, safe call helpers, token storage, and offline-first. Use this skill whenever writing or reviewing a data source or repository, creating DTOs or Room entities, writing mappers, setting up the Ktor HttpClient, handling network errors, or implementing token refresh. Trigger on phrases like "create a repository", "create a data source", "add a DAO", "Ktor client", "write a mapper", "DTO", "Room entity", "network call", "token storage", or "offline-first". See android-adapt-to-codebase before migrating an existing Retrofit-based (or other) data layer to Ktor.
---

# Android / KMP Data Layer

If this project already uses Retrofit (or another networking client) instead of Ktor, see `android-adapt-to-codebase` before migrating it as a side effect of an unrelated task.
 
## Error Handling

This skill uses `Result<T, E>`, `DataError`, and the extension helpers defined in the **android-error-handling** skill. Refer to that skill for the full `Result` wrapper, `DataError` sealed interface, and `map`/`onSuccess`/`onFailure`/`asEmptyResult` extensions.

---

## Data Source vs Repository

- **Data source** — accesses a single data source (local DB, remote API, file system). Most classes in the data layer are data sources.
- **Repository** — combines multiple data sources (e.g., a remote API + a local DB for offline-first). Only use the term "repository" when the class genuinely coordinates multiple sources.

```kotlin
// Single source → data source
interface NoteLocalDataSource {
    suspend fun getNotes(): Result<List<Note>, DataError.Local>
    suspend fun insertNote(note: Note): EmptyResult<DataError.Local>
}

interface NoteRemoteDataSource {
    suspend fun fetchNotes(): Result<List<Note>, DataError.Network>
}

// Multiple sources → repository
interface NoteRepository {
    suspend fun getNotes(): Result<List<Note>, DataError>
    suspend fun sync(): EmptyResult<DataError>
}
```

## Domain Layer Contracts

- Pure Kotlin — no Android/framework imports.
- Contains: domain models, data source/repository **interfaces**, error types.
- **Every data source or repository used by a ViewModel must have an interface in `domain`** — enforces that `presentation` never depends on `data`, and enables testing.
 
---
 
## DTOs and Domain Models
 
- Always separate: DTOs (data layer) ↔ Domain Models (domain layer).
- Domain models never go directly into Room entities or Ktor request/response bodies.
- Mappers are simple extension functions in the data layer's `mapper/` package.
- Mapper names state the **direction**, not the type. The receiver type already says what is being converted, so `toDomain()` / `toEntity()` / `toDto()` are enough, and every mapper in the codebase reads the same way:
 
```kotlin
fun NoteDto.toDomain(): Note = Note(id = id, title = title, ...)
fun Note.toDto(): NoteDto = NoteDto(id = id, title = title, ...)
fun NoteEntity.toDomain(): Note = ...
fun Note.toEntity(): NoteEntity = ...
```

Several `toDomain()` overloads can be imported into one file. Kotlin picks the right one by receiver type. Conversions between error types keep a descriptive name, because their target isn't a layer: `DataError.Network.toCheckoutError()` (see **android-error-handling**).

### One Class per File

Every DTO, entity, and domain model gets its own file named after the class (`NoteDto.kt`, `NoteEntity.kt`). Follow this the same way in `core` and in every feature. Don't group a feature's request and response DTOs into one `NoteDtos.kt`, even when they're small.

| Kind | Package |
|---|---|
| DTOs | `data/remote/model/` |
| Remote API calls | `data/remote/api/` |
| Room entities | `data/local/model/` |
| DAOs | `data/local/dao/` |
| Mappers | `data/mapper/` |
| Repository / data source implementations | `data/repository/` |
 
---
 
## Implementations

- **Data source** — name for what makes it unique, never suffix with `Impl`. Multiple real backings commonly exist for the same interface (Room vs Ktor vs DataStore vs in-memory), so a descriptive name disambiguates which one you're looking at.
- **Repository** — default to `<Entity>RepositoryImpl`. A repository's job is coordinating sources, which the interface name already says — there's nothing left to disambiguate when there's one canonical implementation. Only use a descriptive name if a feature genuinely ships more than one non-test repository implementation with different coordination strategies.

### Data source (single source)

```kotlin
class RoomNoteDataSource(private val dao: NoteDao) : NoteLocalDataSource {
    override suspend fun getNotes(): Result<List<Note>, DataError.Local> {
        return try {
            Result.Success(dao.getAllNotes().map { it.toDomain() })
        } catch (e: Exception) {
            Result.Error(DataError.Local.UNKNOWN)
        }
    }
}
```

### Repository (multiple sources)

```kotlin
class NoteRepositoryImpl(
    private val localDataSource: NoteLocalDataSource,
    private val remoteDataSource: NoteRemoteDataSource
) : NoteRepository {
    override suspend fun getNotes(): Result<List<Note>, DataError> {
        return remoteDataSource.fetchNotes()
            .onSuccess { notes -> localDataSource.insertAll(notes) }
            .onFailure { localDataSource.getNotes() }
    }
}
```

Use names like `RoomNoteDataSource`, `KtorNoteDataSource` for data sources — the name should tell you what the class wraps or how it behaves. Use `NoteRepositoryImpl` for the repository, since coordinating those sources is already what the interface says it does.
 
---
 
## Ktor — HttpClient Factory (`core:data`)
 
Configure the client once. Accept the engine externally so tests can swap in a mock engine:
 
```kotlin
object HttpClientFactory {
    fun create(engine: HttpClientEngine): HttpClient = HttpClient(engine) {
        install(ContentNegotiation) { json() }
        install(Auth) {
            bearer {
                loadTokens { /* load from DataStore */ }
                refreshTokens { /* call refresh endpoint, save new tokens */ }
            }
        }
        install(Logging) { logger = Logger.DEFAULT; level = LogLevel.ALL }
        defaultRequest { contentType(ContentType.Application.Json) }
    }
}
```
 
Inject `HttpClient` via Koin. For KMP, use the platform default engine.
 
---
 
## Ktor — Safe Call Helpers (`core:data`)

Use `safeCall` / `responseToResult` helpers and typed extension functions (`HttpClient.get`, `HttpClient.post`, `HttpClient.delete`) to keep data source call sites clean and uniform. See the **android-error-handling** skill for the full implementation of these helpers.

```kotlin
suspend fun getNotes(): Result<List<NoteDto>, DataError.Network> {
    return httpClient.get(route = "/notes")
}
```
 
---
 
## Token Storage
 
Store tokens in DataStore (in `core:data` or a dedicated `:core:auth` / `:feature:auth:data` module). The Ktor `Auth` plugin reads/writes tokens and handles 401 refresh automatically.
 
---
 
## Room Migrations
 
Prefer `@Database(autoMigrations = [AutoMigration(from = 1, to = 2)])`. Use manual `Migration` objects when the schema change is too complex for auto-migration.
 
---
 
## Offline-First (when applicable)
 
Follow **Room as single source of truth**: fetch from network → persist to Room → expose DB `Flow` to the ViewModel. The ViewModel never observes network responses directly.
 
This pattern is optional — apply it when the project requires offline support.
 
---
 
## Naming Conventions
 
| Thing | Convention | Example |
|---|---|---|
| Data source interface | `<Entity><Local/Remote>DataSource` | `NoteLocalDataSource`, `NoteRemoteDataSource` |
| Data source impl | describe what makes it unique | `RoomNoteDataSource`, `KtorNoteDataSource` |
| Repository interface | `<Entity>Repository` (multi-source only) | `NoteRepository` |
| Repository impl | `<Entity>RepositoryImpl` (descriptive name only if multiple real implementations exist) | `NoteRepositoryImpl` |
| DTO | `<Model>Dto` | `NoteDto` |
| Room entity | `<Model>Entity` | `NoteEntity` |
| Mapper | extension fun on source type, named for the direction | `fun NoteDto.toDomain()`, `fun Note.toEntity()`, `fun Note.toDto()` |
 
---
 
## Checklist: Adding a New Data Source or Repository

- [ ] Define domain model(s) in `feature:domain`
- [ ] Define data source or repository interface in `feature:domain`
- [ ] Define feature-specific error type(s) in `feature:domain` (implement `Error`) — see **android-error-handling** skill
- [ ] Define DTOs and Room entities in `feature:data`, one class per file
- [ ] Write mappers as `toDomain()` / `toEntity()` / `toDto()` extension functions in `feature:data` (`mapper/`)
- [ ] Implement data source (single source) in `feature:data`, named for what makes it unique, or repository (multi-source) in `feature:data`, named `<Entity>RepositoryImpl`
 