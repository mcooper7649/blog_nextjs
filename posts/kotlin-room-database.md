---
title: 'Room Database for Android: Local Persistence with Kotlin, Flow, and KSP'
date: '2026-12-21'
image: cover.jpg
excerpt: Store structured data on-device with Room. Entities, DAOs, Flow-based queries, migrations, and how to wire it into a ViewModel and Compose screen.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A wooden cabinet of small labelled drawers standing open on a workshop bench, one drawer glowing vermilion, with a brass key resting beside it'
---

Almost every Android app eventually needs to keep data on the device: a to-do list, cached API responses, a draft the user has not submitted yet. Android ships with SQLite, but writing raw SQL strings and cursor-handling code by hand is verbose and easy to get wrong.

**Room** is Jetpack's persistence library that sits on top of SQLite. You describe tables as Kotlin classes, write queries as annotated functions, and Room checks your SQL **at compile time**. It also integrates with Kotlin coroutines and `Flow`, so your UI can react when data changes.

This post builds a small notes store from scratch. It pairs well with the [Kotlin Coroutines](/posts/kotlin-coroutines-android) post, since Room's suspend functions and `Flow` return types build directly on them.

## Setup

Room generates code at build time. Use **KSP** (Kotlin Symbol Processing), which has replaced `kapt` as the recommended processor. In your module's `build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.devtools.ksp") // version must match your Kotlin version
}

dependencies {
    val roomVersion = "2.6.1" // check the Room release page for the latest stable
    implementation("androidx.room:room-runtime:$roomVersion")
    implementation("androidx.room:room-ktx:$roomVersion")
    ksp("androidx.room:room-compiler:$roomVersion")
}
```

`room-ktx` adds the coroutine and `Flow` support. The KSP plugin version must correspond to your Kotlin version, so copy the pair from the KSP release notes rather than guessing.

## The three pieces

Room has three building blocks: an **entity** (a table), a **DAO** (the queries), and a **database** class that ties them together.

### Entity

```kotlin
import androidx.room.Entity
import androidx.room.PrimaryKey

@Entity(tableName = "notes")
data class Note(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val body: String,
    val pinned: Boolean = false,
    val updatedAt: Long = System.currentTimeMillis()
)
```

Each property becomes a column. Passing `id = 0` on insert tells Room to generate a value.

### DAO

A Data Access Object is an interface. Room writes the implementation.

```kotlin
import androidx.room.*
import kotlinx.coroutines.flow.Flow

@Dao
interface NoteDao {

    @Query("SELECT * FROM notes ORDER BY pinned DESC, updatedAt DESC")
    fun observeAll(): Flow<List<Note>>

    @Query("SELECT * FROM notes WHERE id = :id")
    suspend fun getById(id: Long): Note?

    @Query("SELECT * FROM notes WHERE title LIKE '%' || :term || '%'")
    fun search(term: String): Flow<List<Note>>

    @Insert
    suspend fun insert(note: Note): Long

    @Update
    suspend fun update(note: Note)

    @Delete
    suspend fun delete(note: Note)
}
```

A few things worth noticing:

- **`suspend` functions** run off the main thread automatically. Room refuses to run queries on the main thread by default.
- **`Flow<List<Note>>`** is a stream. Room re-runs the query and emits a new list whenever the `notes` table changes, so the UI stays current without manual refreshing.
- `@Insert` returns the new row id when the return type is `Long`.
- `:term` binds a parameter safely. Never concatenate user input into the query string yourself.
- If a query references a column that does not exist, the build fails. That is the compile-time check paying off.

### Database

```kotlin
import android.content.Context
import androidx.room.Database
import androidx.room.Room
import androidx.room.RoomDatabase

@Database(entities = [Note::class], version = 1, exportSchema = true)
abstract class AppDatabase : RoomDatabase() {
    abstract fun noteDao(): NoteDao

    companion object {
        @Volatile private var instance: AppDatabase? = null

        fun get(context: Context): AppDatabase =
            instance ?: synchronized(this) {
                instance ?: Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "app.db"
                ).build().also { instance = it }
            }
    }
}
```

Build **one** database instance per process; it is expensive to create. The singleton above does that. In a larger app you would normally let a dependency injection library such as Hilt provide it instead.

## Connecting it to a ViewModel

Keep database access out of composables and activities. Expose the data through a `ViewModel` and turn the `Flow` into state:

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.launch

class NotesViewModel(private val dao: NoteDao) : ViewModel() {

    val notes: StateFlow<List<Note>> = dao.observeAll()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = emptyList()
        )

    fun addNote(title: String, body: String) {
        viewModelScope.launch {
            dao.insert(Note(title = title, body = body))
        }
    }

    fun togglePin(note: Note) {
        viewModelScope.launch {
            dao.update(note.copy(pinned = !note.pinned, updatedAt = System.currentTimeMillis()))
        }
    }

    fun remove(note: Note) {
        viewModelScope.launch { dao.delete(note) }
    }
}
```

`SharingStarted.WhileSubscribed(5_000)` keeps the upstream query alive for five seconds after the last collector leaves, which survives configuration changes like rotation without re-querying, but stops work when the app goes to the background.

## Showing the list in Compose

With the `lifecycle-runtime-compose` artifact, collect the state in a lifecycle-aware way:

```kotlin
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun NotesScreen(viewModel: NotesViewModel) {
    val notes by viewModel.notes.collectAsStateWithLifecycle()

    LazyColumn {
        items(notes, key = { it.id }) { note ->
            ListItem(
                headlineContent = { Text(note.title) },
                supportingContent = { Text(note.body, maxLines = 2) },
                trailingContent = {
                    IconButton(onClick = { viewModel.togglePin(note) }) {
                        Icon(
                            imageVector = if (note.pinned) Icons.Filled.Star else Icons.Outlined.Star,
                            contentDescription = "Toggle pin"
                        )
                    }
                }
            )
        }
    }
}
```

Insert, update, or delete a note and the list re-renders on its own. There is no "reload" call anywhere. The single source of truth is the database.

## Relationships

Room does not do object references between entities. Instead, you model a relation with a foreign key and fetch the combined shape with `@Relation`:

```kotlin
@Entity(
    tableName = "tags",
    foreignKeys = [ForeignKey(
        entity = Note::class,
        parentColumns = ["id"],
        childColumns = ["noteId"],
        onDelete = ForeignKey.CASCADE
    )],
    indices = [Index("noteId")]
)
data class Tag(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val noteId: Long,
    val label: String
)

data class NoteWithTags(
    @Embedded val note: Note,
    @Relation(parentColumn = "id", entityColumn = "noteId")
    val tags: List<Tag>
)

// In the DAO:
@Transaction
@Query("SELECT * FROM notes")
fun observeWithTags(): Flow<List<NoteWithTags>>
```

Add an index on the foreign key column; without it, deleting a parent row forces a scan of the child table. `@Transaction` makes Room run the two underlying queries atomically so you never see a half-updated result.

## Migrations: the part that bites later

When you change an entity, you must bump the `version` and tell Room how to upgrade existing installs. If you do not, Room throws on startup rather than guessing. Here is a migration that adds a column:

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE notes ADD COLUMN archived INTEGER NOT NULL DEFAULT 0")
    }
}

Room.databaseBuilder(context.applicationContext, AppDatabase::class.java, "app.db")
    .addMigrations(MIGRATION_1_2)
    .build()
```

Note the `DEFAULT 0`: the SQL must match what Room expects for the new `val archived: Boolean = false` property, or schema validation fails at runtime.

Two practices make migrations manageable:

1. **Export schemas.** With `exportSchema = true` and a KSP argument pointing at a directory, Room writes a JSON file per version. Commit them to Git so you can see exactly how each version looked.

   ```kotlin
   ksp {
       arg("room.schemaLocation", "$projectDir/schemas")
   }
   ```

2. **Test migrations.** The `room-testing` artifact provides `MigrationTestHelper`, which creates a database at the old version, runs your migration, and validates the result against the exported schema.

For simple additive changes, Room also supports `autoMigrations` in the `@Database` annotation, which generates the SQL from two exported schemas. Renames and deletions need an `AutoMigrationSpec`.

Avoid `fallbackToDestructiveMigration()` for real user data. It silently wipes the database when no migration is found, which is fine for a prototype and a disaster in production.

## Type converters

SQLite stores integers, reals, text, and blobs. For anything else, such as `Instant` or an enum, supply a converter:

```kotlin
class Converters {
    @TypeConverter
    fun toInstant(value: Long?): Instant? = value?.let(Instant::ofEpochMilli)

    @TypeConverter
    fun fromInstant(instant: Instant?): Long? = instant?.toEpochMilli()
}

@Database(entities = [Note::class], version = 1)
@TypeConverters(Converters::class)
abstract class AppDatabase : RoomDatabase() { /* ... */ }
```

Prefer simple scalar conversions like this. Serializing whole lists into a JSON string column works but makes the data unqueryable; a separate table is usually the better design.

## Testing the DAO

An in-memory database is fast and leaves nothing behind:

```kotlin
@RunWith(AndroidJUnit4::class)
class NoteDaoTest {
    private lateinit var db: AppDatabase
    private lateinit var dao: NoteDao

    @Before fun setUp() {
        db = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            AppDatabase::class.java
        ).build()
        dao = db.noteDao()
    }

    @After fun tearDown() = db.close()

    @Test fun insertedNoteIsObserved() = runTest {
        dao.insert(Note(title = "Hello", body = "World"))
        val notes = dao.observeAll().first()
        assertEquals("Hello", notes.single().title)
    }
}
```

## Summary

- Room = entities (tables) + DAOs (compile-time-checked queries) + one database class.
- Return `Flow` from queries you want the UI to observe; use `suspend` for one-shot reads and writes.
- Expose data through a `ViewModel` with `stateIn`, and collect with `collectAsStateWithLifecycle`.
- Index foreign keys, wrap relation queries in `@Transaction`.
- Export schemas, write real migrations, and test them before shipping a schema change.

Once local data is solid, a natural next step is a repository layer that fetches from a network API and writes into Room, so the database stays the single source of truth and the app works offline.
