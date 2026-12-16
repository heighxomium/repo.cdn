---
name: kotlin-codebase-optimization
description: >-
 Make a Kotlin / Android codebase measurably faster, lighter, and more responsive without sacrificing readability or correctness. Use for performance reviews, refactors, new features, and build optimization. Covers language-level efficiency, collections, coroutines and Flow, memory, Compose and Views, architecture, I/O, and build tooling.
---

# Kotlin Codebase Efficiency & Optimization Skill

## 1. Purpose

Use this skill when the goal is to make the overall Kotlin codebase efficient and optimized.

Efficient means:
- Less CPU work per user action
- Fewer allocations and less GC pressure
- Less memory retained over time
- Faster startup, navigation, and list scrolling
- Less network, disk, and battery use
- Smaller APK / AAB and faster builds where it does not hurt runtime

Optimized does **not** mean:
- Clever code that is hard to read
- Micro-optimizations everywhere
- Sacrificing correctness, null-safety, or testability for speed
- Optimizing code that is not hot

## 2. When to Apply

### Always apply
- Idiomatic, low-cost efficiency: correct collection choice, avoiding repeated work in loops / composables, avoiding needless allocations, structured concurrency, proper dispatcher use.
- Architecture choices that prevent waste: caching, pagination, single source of truth, unidirectional data flow.

### Apply only after profiling
- Manual inlining, pooling, custom data structures, reflection removal, custom serializers, native code, aggressive caching.
- Any change that makes code harder to read or maintain.

### Do not apply
- Optimizations based on a guess.
- Optimizations that break public API, accessibility, or tests.
- Optimizations that save < 1% in a cold path but add complexity.

## 3. Core Principles

### 3.1 Measure first, then optimize

1. Reproduce the slow path: startup, screen open, scroll, search, sync, image load.
2. Profile with real data and release-like build. Debug builds lie.
3. Form a hypothesis: CPU, allocation, I/O, layout, recomposition, or blocking main thread.
4. Change one thing at a time.
5. Re-measure. Keep only changes with a real, repeatable gain.
6. Add a regression guard if the path is critical: benchmark, test, or perf assertion.

### 3.2 Optimize the hot path

- 90% of time is spent in 10% of code. Find that 10%.
- Hot paths: `onDraw`, `onBindViewHolder`, Composable bodies, `collect`, `map` / `transform`, serializers, database queries, RecyclerView / LazyList item content, image decoding, list diffing.
- Cold paths: settings screens, one-time setup, error dialogs. Keep them simple and readable.

### 3.3 Prefer clarity until proven otherwise

Order of preference:
1. Correct and readable
2. Correct, readable, and efficient by construction
3. Correct and fast, with a comment explaining *why* it is non-obvious

If a fast version needs a comment to be understood, it needs the comment.

### 3.4 Do work once, as late as possible, and only if needed

- Cache expensive computed values.
- Defer work until it is visible / requested.
- Cancel work that is no longer needed.
- Avoid doing the same work in every frame, recomposition, bind, or emission.

## 4. Optimization Workflow

Use this loop for any performance task:

```text
1. DEFINE: What is slow? Which screen / action / metric? What is the target?
   Example: "Home feed first frame < 800ms on mid-range device, scroll jank < 2%"

2. BASELINE: Measure before change.
   - Startup: App Startup / Macrobenchmark
   - Scroll: Frame timing / JankStats
   - Memory: Profiler heap dump, allocation tracking
   - Network: payload size, request count, cache hit rate

3. PROFILE: Find the top 3 contributors.
   - CPU: method trace, flame graph
   - Allocation: allocation tracking
   - Main thread: StrictMode, ANR traces, blocking calls
   - Compose: Layout Inspector recomposition counts, Composition Tracing

4. FIX: Smallest change that addresses the root cause.

5. VERIFY: Re-run same scenario, same device, same data.
   - If no improvement -> revert.
   - If improvement but readability drops sharply -> keep only if gain is large.

6. GUARD: Add benchmark / test / note so it does not regress.
```

Never ship an optimization without a before / after number, even if the number is informal: "scroll stutter gone on test device" is better than no note, but "p95 frame time 24ms -> 14ms" is best.

## 5. Kotlin Language-Level Efficiency

### 5.1 Immutability and references

- Prefer `val` over `var`. It enables compiler reasoning, prevents accidental re-assignment, and makes caching safe.
- Prefer immutable `List` / `Map` / `Set` for data passed across layers. Mutate locally, expose immutably.
- Do not defensively copy large collections on every access. Copy at the boundary once, or expose `List` view.

```kotlin
// BAD: copies on every access
val items: List<Item> get() = _items.toList()

// GOOD: expose read-only view, mutate internally only
private val _items = mutableListOf<Item>()
val items: List<Item> get() = _items
```

### 5.2 `when`, `if`, and branching

- Prefer `when` with exhaustive sealed types over chains of `is` checks + casts.
- Put the most common branch first when order matters and profiling shows it.
- Avoid repeated `is` checks in a loop; check once and smart-cast.

### 5.3 Data classes, value classes, and wrappers

- Use `data class` for models that need `equals` / `copy`. Do not use `data class` for huge objects copied on every update if only one field changes and identity matters — consider a regular class with explicit update.
- Use `@JvmInline value class` to get type safety without allocation in most cases.

```kotlin
@JvmInline
value class UserId(val value: String)

@JvmInline
value class Millis(val value: Long)
```

- Avoid wrapping primitives in nullable boxes in hot loops. Prefer primitive types and sentinel values where safe, or restructure to avoid the loop.
- Avoid `Any` / `Map<String, Any>` for hot models. Typed models are faster to read, serialize, and diff.

### 5.4 Sealed hierarchies over strings / ints

```kotlin
// BAD: stringly-typed, easy to typo, slow to compare, no exhaustiveness
fun handle(state: String) { if (state == "loading") { } }

// GOOD: compiler-checked, fast, exhaustive
sealed interface UiState {
    data object Loading : UiState
    data class Success(val items: List<Item>) : UiState
    data class Error(val message: String) : UiState
}
```

### 5.5 Inline functions and lambdas

- Use `inline` for higher-order functions called in hot paths, especially `map`, `filter`, custom `measure`, `withLock`, or DSL builders that are called per-frame / per-item.
- Do not mark every higher-order function `inline`. Inlining increases code size and can hurt instruction cache if overused.
- Use `crossinline` / `noinline` intentionally when a lambda must not be inlined.

```kotlin
inline fun <T> measureTime(name: String, block: () -> T): T {
    val start = System.nanoTime()
    return block().also {
        // log only in debug
    }
}
```

### 5.6 Avoid reflection

- Reflection is slow, breaks R8 / obfuscation, and hides errors until runtime.
- Prefer: sealed types, explicit `when`, codegen serializers (`kotlinx.serialization`), manual mappers, dependency injection with codegen (Hilt / KSP) over runtime reflection.
- If reflection is unavoidable, cache `KClass` / `KFunction` lookups, never look them up in a loop.

### 5.7 String handling

- Use `buildString` instead of `+` in loops.
- Use `StringBuilder` with initial capacity when size is predictable.
- Avoid `String.format()` in hot paths; use string templates or manual building.
- Avoid regex in hot paths. Precompile `Regex` once as a `private val`, or use plain `contains`, `startsWith`, `split` with char delimiters.

```kotlin
// BAD: creates Regex + strings on every call
fun isValid(input: String) = input.matches(Regex("[a-z]+"))

// GOOD: compiled once
private val VALID = Regex("[a-z]+")
fun isValid(input: String) = VALID.matches(input)
```

### 5.8 Lazy, lateinit, and delegation

- Use `by lazy` for expensive objects that may never be used. Use `LazyThreadSafetyMode.NONE` only when you can prove single-thread access; default is safer.
- Do not use `by lazy` for cheap values — the delegate adds overhead.
- Prefer constructor injection over `lateinit var` where possible. `lateinit` hides initialization order bugs.
- Avoid custom delegates in hot getters. A plain `val` is faster.

### 5.9 Nullability and smart casts

- Keep nullability honest. Avoid `!!` — it crashes and prevents compiler optimization. Use `?.let`, early return, or `requireNotNull` with a message.
- Avoid boxing nullable primitives in tight loops. If a loop needs `Int?`, consider separating the null check outside the loop.

### 5.10 Scope functions — choose for readability, not cleverness

- `let` / `run` / `apply` / `also` / `with` do not change performance meaningfully. Choose the one that reads best.
- Do not nest scope functions 3+ deep. Extract a named function instead.

### 5.11 Exceptions

- Never use exceptions for control flow. They are expensive and obscure intent.
- Use `Result`, sealed `Outcome`, or nullable return for expected failures (validation, network, parsing).
- Reserve exceptions for truly exceptional, programmer-error cases.

### 5.12 Enum vs sealed, constants

- Prefer `sealed interface` / `enum` with properties over int constants.
- For very hot, high-frequency checks (e.g., per-frame state machine), a simple `Int` constant can be faster than enum, but only use it if profiling proves it and you document it. Default to type-safe enums.
- Use `const val` for compile-time constants in `companion object` or top-level. It avoids a field lookup.

## 6. Collections — The Highest-Leverage Area

### 6.1 Choose the right collection

| Need | Use | Avoid |
|---|---|---|
| Ordered, index access | `List` / `ArrayList` | `LinkedList` |
| Unique, fast contains | `HashSet` / `Set` | `List.contains` in loop |
| Key lookup | `Map` / `HashMap` | Linear search in List |
| Queue / FIFO | `ArrayDeque` | `LinkedList` |
| Primitive numbers in bulk | `IntArray`, `LongArray`, `FloatArray` | `List<Int>` (boxed) |
| Small, fixed size | `listOf` / array | Mutable + copy on every update |

### 6.2 Avoid O(n^2) patterns

This is the most common Kotlin performance bug.

```kotlin
// BAD: O(n*m) — contains() scans the list every time
val filtered = items.filter { it.id !in blockedIdsList }

// GOOD: O(n+m) — Set lookup is O(1)
val blocked = blockedIdsList.toHashSet()
val filtered = items.filter { it.id !in blocked }
```

Other O(n^2) traps:
- `list.contains()` inside another loop
- `distinct()` + `sorted()` repeated on same data
- Nested `filter { }` / `map { }` that re-scan the same list
- `indexOf` in a loop

### 6.3 Chain vs Sequence

- For **1-2 operations on small lists** (< 100 items), a normal `List` chain is fine and often faster.
- For **3+ operations, large lists, or early exit** (`first`, `take`, `any`), use `asSequence()` to avoid intermediate lists.

```kotlin
// BAD for large list: creates 3 intermediate lists
items.filter { it.active }.map { it.name }.take(10)

// GOOD: lazy, stops early, one pass
items.asSequence().filter { it.active }.map { it.name }.take(10).toList()
```

- Do not use `Sequence` for tiny lists in hot UI code if it adds overhead — measure if unsure.

### 6.4 Avoid intermediate allocations

- Prefer `mapTo`, `filterTo`, `flatMapTo` with a pre-sized destination when you already have a mutable list.
- Prefer `for` loop over chained `map` + `filter` in extremely hot code (per-frame, per-pixel, per-item in 10k+ lists) — but keep the chained version if the hot path is not proven.
- Pre-size collections when size is known: `ArrayList(capacity)`, `HashMap(capacity)`, `buildList(capacity)`.

```kotlin
// GOOD: single allocation, known size
val result = buildList(items.size) {
    for (item in items) if (item.active) add(item.name)
}
```

### 6.5 Sorting and distinct

- Sort once, reuse. Do not sort in a getter, Composable, or `bind`.
- Use `sortedBy` with a key selector that is cheap. Cache the key if computing it is expensive.
- Use `distinctBy { it.id }` instead of `distinct()` when equality is heavy.

### 6.6 Copying

- `toList()` / `toMutableList()` / `copy()` are allocations. Only copy at trust boundaries.
- In `StateFlow` / Compose state, copying a whole list for one item change is okay for small lists. For large lists, consider:
  - Updating by index in a `SnapshotStateList`
  - Using stable IDs + `LazyList` key
  - Paging / chunked updates

## 7. Coroutines, Flow, and Concurrency

### 7.1 Dispatchers — never block the main thread

| Work | Dispatcher |
|---|---|
| UI, Compose state, View updates | `Dispatchers.Main` / `Main.immediate` |
| CPU work: parsing, sorting, mapping, image processing | `Dispatchers.Default` |
| Blocking I/O: file, database, network (if not already suspend) | `Dispatchers.IO` |
| Never | Blocking call on Main |

```kotlin
// BAD: blocks UI
fun load() { val data = File("...").readText() }

// GOOD: suspend + IO
suspend fun load(): String = withContext(Dispatchers.IO) {
    File("...").readText()
}
```

- Do not use `runBlocking` in production Android code except in tests or very narrow bridge code.
- Do not use `GlobalScope`. It leaks, is untestable, and cannot be cancelled.

### 7.2 Structured concurrency

- Always launch in a scope tied to a lifecycle: `viewModelScope`, `lifecycleScope`, `rememberCoroutineScope`.
- Cancel work when the screen / ViewModel is gone. Use `viewModelScope` + `repeatOnLifecycle(STARTED)` for UI collection.
- Use `supervisorScope` when one child failing should not cancel siblings. Use plain `coroutineScope` when failure should propagate.

### 7.3 Flow efficiency

- **Cold vs Hot:** Use `StateFlow` for UI state (always has a value, conflated), `SharedFlow` for events, cold `Flow` for one-shot streams.
- **Conflation:** `StateFlow` conflates — rapid emissions do not cause rapid UI work. Do not use `MutableSharedFlow(replay = 0)` for UI state; you will lose values.
- **Avoid re-collecting expensive flows:** Use `stateIn` / `shareIn` with `SharingStarted.WhileSubscribed(5000)` to share one upstream subscription.

```kotlin
val uiState: StateFlow<UiState> = repository.items
    .map { toUiState(it) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Loading)
```

- **Debounce / distinct:** Use `debounce` for search input, `distinctUntilChanged` to avoid re-emitting identical state, `filter` early before expensive `map`.

```kotlin
query
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { repo.search(it) }
```

- **`flatMapLatest` vs `flatMapConcat` vs `flatMapMerge`:** Use `flatMapLatest` for search / filter where only the latest matters (cancels stale work). Use `flatMapConcat` only when order matters. Use `flatMapMerge` with a `concurrency` limit for parallel work.

- **Buffering:** Default Flow is suspending. Add `buffer()` / `conflate()` only when producer is faster than consumer and dropping / buffering is acceptable. Do not add `buffer(Channel.UNLIMITED)` blindly — it can OOM.

- **Do not collect Flow in a loop:** Collect once per lifecycle. Transform with operators instead of nested `collect` calls.

### 7.4 Parallelism

- Use `async` + `await` for independent I/O that can run in parallel. Use `coroutineScope` so failures cancel siblings.

```kotlin
// GOOD: parallel, structured
val (user, posts) = coroutineScope {
    val userDeferred = async { repo.getUser() }
    val postsDeferred = async { repo.getPosts() }
    userDeferred.await() to postsDeferred.await()
}
```

- Limit parallelism for network / DB. Do not launch 100 `async` calls at once; chunk or use `Semaphore` / `flatMapMerge(concurrency = 4)`.

### 7.5 Caching in ViewModel / Repository

- Cache the last successful result in memory (`StateFlow` + repository cache) so rotation / re-navigation does not refetch.
- Use a single source of truth. Do not keep the same list in ViewModel, Fragment, and Adapter simultaneously.

### 7.6 Timeouts and cancellation

- Use `withTimeoutOrNull` for network / DB calls that must not hang UI.
- Check `ensureActive()` in long loops so cancellation actually stops work.
- Do not swallow `CancellationException` — rethrow it.

```kotlin
for (item in hugeList) {
    ensureActive()
    process(item)
}
```

## 8. Memory, Allocation, and GC

### 8.1 Allocation rules

- Allocation in a hot path is the #1 cause of jank. GC pauses on scroll / animation are visible.
- Avoid creating objects in:
  - `onDraw`, `onMeasure`, `onLayout`
  - Composable bodies that recompose often
  - `onBindViewHolder` / Lazy item content
  - Loops over large collections
  - `Flow.map` / `transform` that emits frequently

```kotlin
// BAD: allocates Paint + Rect every frame
override fun onDraw(canvas: Canvas) {
    val paint = Paint()
    canvas.drawRect(Rect(0,0,100,100), paint)
}

// GOOD: reuse
private val paint = Paint()
private val rect = Rect()
override fun onDraw(canvas: Canvas) {
    rect.set(0,0,100,100)
    canvas.drawRect(rect, paint)
}
```

- In Compose, hoist objects that do not depend on state: `remember` them or make them `private val` outside the Composable.

### 8.2 Leaks

- Never hold `Activity` / `Context` / `View` in a `static` / `object` / long-lived singleton.
- Use `applicationContext` for long-lived work. Use Activity Context only for UI.
- Cancel coroutines, unregister listeners, remove callbacks in `onCleared` / `onDestroyView`.
- Use `WeakReference` only as a last resort; fixing the lifecycle is better.
- Check with LeakCanary in debug. Fix every leak in a screen that is opened often.

### 8.3 Bitmaps and images

- Load images at the size they will be displayed. Do not decode a 4000px photo into a 120dp avatar.
- Use Coil / Glide with `size`, `scale`, and disk + memory cache. Do not write a custom decoder unless you have a measured reason.
- Recycle / clear image requests in `onViewRecycled` / when a Lazy item leaves composition.
- Prefer WebP / AVIF over PNG for photos; SVG / VectorDrawable for icons.

### 8.4 Large data

- Do not hold the entire dataset in memory if only a window is visible. Use Paging 3.
- Do not keep parsed JSON / DTOs + domain models + UI models for the same data in memory at once if the list is large. Map once and drop the DTO.
- Use `WeakReference` / LRU cache (`LruCache`) for image / parsed caches with a size cap. Unbounded caches are leaks.

## 9. Android UI — Views

### 9.1 Layout

- Prefer `ConstraintLayout` with flat hierarchy over nested `LinearLayout` / `RelativeLayout`.
- Avoid deep nesting: each level costs measure + layout.
- Use `<merge>`, `<include>`, `ViewStub` for rarely used views. Inflate lazily.
- Avoid `wrap_content` in scrolling lists where it forces double measurement. Use fixed / `match_parent` + constraints where possible.
- Do not do I/O, parsing, or heavy formatting in `onBindViewHolder`.

### 9.2 RecyclerView / Lists

- Use `ListAdapter` + `DiffUtil` with stable IDs. Do not call `notifyDataSetChanged()` — it rebinds everything.
- Implement `areItemsTheSame` (by ID) and `areContentsTheSame` (by content) correctly. A wrong `areContentsTheSame` causes either missed updates or full rebinds.
- Set `setHasFixedSize(true)` when item size does not change.
- Use `RecyclerView.RecycledViewPool` for nested lists.
- Preload / prefetch: `setInitialPrefetchItemCount`, Paging prefetch distance.
- Keep `onCreateViewHolder` cheap; inflate once, bind fast.

### 9.3 Overdraw and rendering

- Reduce overdraw: do not stack opaque backgrounds. Use `android:background="@null"` where a parent already paints.
- Avoid `alpha` on large views in lists; it forces off-screen buffers.
- Avoid shadows / elevation on many scrolling items; use a static drawable if needed.

## 10. Jetpack Compose — Performance Rules

Compose is fast when state is well-scoped, and slow when state is broad.

### 10.1 State scoping

- Hoist state to the lowest common owner. Do not put a text field's state in the screen-level ViewModel if only one composable needs it.
- Use `remember` for state that survives recomposition, `rememberSaveable` only for state that must survive config change / process death.
- Prefer immutable, stable state. Mark models `@Immutable` / `@Stable` only when true. Lying to the compiler causes wrong skips.

```kotlin
@Immutable
data class ItemUiState(
    val id: String,
    val title: String,
    val isSelected: Boolean,
)
```

### 10.2 Recomposition

- **Split composables:** A large Composable that reads one changing value recomposes everything. Split it so only the changing part recomposes.

```kotlin
// BAD: whole screen recomposes when count changes
@Composable
fun Screen(count: Int) {
    Header() // recomposes too
    Counter(count)
}

// GOOD: isolate the changing part
@Composable
fun Screen(count: Int) {
    Header()
    Counter(count) // only this recomposes
}
```

- **Pass lambdas stably:** Use method references or `remember`ed lambdas. Creating a new lambda on every recomposition breaks skippability.

```kotlin
// BAD: new lambda every recomposition
Item(onClick = { viewModel.onClick(item.id) })

// GOOD: stable
Item(onClick = viewModel::onClick) // if signature matches
// or
val onClick = remember(item.id) { { viewModel.onClick(item.id) } }
```

- **Keys in Lazy lists:** Always pass `key = { it.id }` to `LazyColumn` / `LazyRow` / `LazyGrid`. Without keys, reordering / insertion causes wrong animations and rebinds.

```kotlin
LazyColumn {
    items(items, key = { it.id }) { item ->
        ItemRow(item)
    }
}
```

- **Avoid reading state in high-level composables:** Read `StateFlow` / `collectAsState` as low as possible. Do not collect the whole `UiState` at the top and pass every field down if only a leaf needs one field — use `derivedStateOf` or split collectors.

- **Use `derivedStateOf` for derived values:** It only recomputes when its inputs change.

```kotlin
val showFab by remember {
    derivedStateOf { listState.firstVisibleItemIndex == 0 }
}
```

### 10.3 Lazy layouts

- Use `LazyColumn` / `LazyRow` / `LazyVerticalGrid` for any list that can scroll off-screen. Never use `Column` + `verticalScroll` for a long list.
- Keep item content cheap. Do not parse, format dates, or load images synchronously in the item. Format once in ViewModel / mapper.
- Use `contentType` for heterogeneous lists so Compose can reuse item slots efficiently.

### 10.4 Images and modifiers

- Do not use `Modifier.fillMaxSize()` + `clip` + `background` in a chain that forces extra layers unless needed.
- Order modifiers intentionally: `size` before `padding` is cheaper than the reverse in some cases; measure if it matters.
- Use `graphicsLayer` for alpha / scale / translation animations — it avoids recomposition and layout.

### 10.5 Stability — what breaks skippability

Unstable types that force recomposition:
- `List` / `Map` without `@Immutable` (mutable interface)
- `var` properties in a class
- `Any`, `Date`, `MutableState` passed directly

Fix by:
- Using immutable `data class` + `@Immutable`
- Wrapping lists in a stable holder
- Passing primitives / stable IDs instead of whole objects when only one field is needed

## 11. Architecture for Efficiency

### 11.1 Layering

```
UI (Compose / Views)  ->  ViewModel  ->  Repository  ->  DataSource (DB / Network / File)
```

- ViewModel: holds UI state, launches coroutines, transforms data. No Android Context, no I/O directly.
- Repository: single source of truth, caching, merging DB + network. No UI logic.
- DataSource: raw I/O only. No business logic.

### 11.2 Single source of truth

- One owner for each piece of data. If the DB is the source, UI observes DB. If memory cache is the source, repository owns it.
- Do not duplicate the same list in 3 places and try to keep them in sync — that is both slow and buggy.

### 11.3 Unidirectional data flow

- State flows down, events flow up. `UiState` is immutable, events are one-shot.
- Avoid two-way binding that triggers a full state copy on every keystroke for a large form. Debounce or use local state + commit on submit.

### 11.4 Pagination

- Use Paging 3 for any list that can exceed ~100 items. It loads pages, drops off-screen pages, and handles placeholders.
- Page size: 20-50 for network, 50-100 for local DB is a good starting point. Tune by measuring scroll smoothness vs request count.
- Do not load "all" to sort / filter in memory. Push sort / filter to DB / server when possible.

### 11.5 Mapper discipline

- Map DTO -> Domain -> UI once, at the boundary. Do not map in Composable / ViewHolder / getter.
- Keep mappers pure, testable, and allocation-aware. Reuse formatters (`DateTimeFormatter`, `NumberFormat`) as `private val` — they are expensive to create.

```kotlin
private val dateFormatter = DateTimeFormatter.ofPattern("MMM d")
fun ItemDto.toUi(): ItemUiState = ItemUiState(
    id = id,
    title = title,
    formattedDate = dateFormatter.format(date)
)
```

## 12. I/O, Network, and Database

### 12.1 Network

- **Reduce requests:** Batch, paginate, and use `ETag` / `If-Modified-Since` / cache headers. Do not refetch data you already have.
- **Reduce payload:** Request only needed fields (GraphQL / `select=` / sparse fieldsets), use gzip, use pagination, use delta / incremental sync.
- **Cache:** Use OkHttp disk cache + in-memory cache for repeatable GETs. Cache with TTL, not forever.
- **Debounce and cancel:** Debounce search / typeahead, cancel stale requests with `flatMapLatest` / `Call.cancel()`.
- **Retry with backoff:** Exponential backoff + jitter, max 3 attempts for idempotent GETs. Do not retry non-idempotent POSTs blindly.
- **Serialize once:** Parse JSON on `Dispatchers.Default`, not Main. Use `kotlinx.serialization` with codegen (fast, no reflection). Avoid Gson reflection in hot paths if you can use codegen.
- **Avoid N+1:** Do not fetch a list then fetch each item in a loop. Use a batch endpoint or parallel `async` with a concurrency cap.

```kotlin
// BAD: N+1, sequential
for (id in ids) { repo.getDetail(id) }

// GOOD: batch if available, else bounded parallel
coroutineScope {
    ids.chunked(10).map { chunk ->
        async { repo.getDetails(chunk) }
    }.awaitAll()
}
```

### 12.2 Database (Room / SQLDelight)

- Index columns used in `WHERE`, `ORDER BY`, `JOIN`. An unindexed query on a large table is the most common DB slowness.
- Use `SELECT` with explicit columns, not `SELECT *`, especially for large tables.
- Use `Flow` from Room for reactive lists; Room only re-queries when the table changes.
- Use transactions for bulk inserts / updates. One transaction for 1000 rows is ~100x faster than 1000 transactions.
- Use `suspend` DAO methods, never blocking calls on Main.
- Use FTS for full-text search instead of `LIKE %term%` on large tables.

```kotlin
// BAD: 1000 transactions
items.forEach { dao.insert(it) }

// GOOD: 1 transaction
@Transaction
suspend fun insertAll(items: List<Item>) {
    items.forEach { dao.insert(it) }
}
```

### 12.3 Files and Preferences

- Use DataStore (Proto / Preferences) for small settings. Use files / DB for large data. Do not store large JSON in SharedPreferences / DataStore Preferences.
- Read files off Main, cache parsed result.
- Do not write to disk on every keystroke. Debounce writes (e.g., 500ms after last change).

## 13. Build, Startup, and APK Size

### 13.1 Startup

- Keep `Application.onCreate` minimal. Defer everything that is not needed for first frame.
- Use `App Startup` library or manual lazy init. Do not init analytics, crash reporting, image loaders, and DB all synchronously at startup if the first screen does not need them.
- Use Baseline Profiles + Macrobenchmark to measure startup. Add a baseline profile for the critical user journey (home -> detail).
- Use R8 full mode, resource shrinking, and `isMinifyEnabled = true` for release.

### 13.2 Build config

```kotlin
// build.gradle.kts — release
buildTypes {
    release {
        isMinifyEnabled = true
        isShrinkResources = true
        proguardFiles(
            getDefaultProguardFile("proguard-android-optimize.txt"),
            "proguard-rules.pro"
        )
    }
}
```

- Keep `minifyEnabled` on for release, off for debug (faster debug builds).
- Use KSP, not KAPT, for annotation processing. KAPT is slower and less incremental.
- Enable Gradle configuration cache, parallel builds, and build cache for faster local builds.
- Split by ABI / density if APK size matters, or use AAB.

### 13.3 Dependencies

- Audit dependencies: each one adds method count, startup cost, and APK size.
- Prefer small, focused libraries over large all-in-one SDKs.
- Remove unused dependencies. Use `./gradlew :app:dependencies` to find them.
- Keep Kotlin, Compose, and AGP versions aligned. Mismatched versions cause duplicate classes and larger builds.

### 13.4 Code size

- Use R8 / Proguard keep rules narrowly. `-keep class ** { *; }` defeats shrinking.
- Prefer `sealed` + `when` over reflection-based routing.
- Avoid generating huge `when` tables or giant string tables in code.

## 14. Benchmarking and Profiling — What to Use When

| Goal | Tool |
|---|---|
| Startup, scroll, navigation | Macrobenchmark + Baseline Profiles |
| Single function / algorithm | Microbenchmark (JMH) |
| Frame jank | JankStats, FrameMetrics, GPU Profiler |
| Recomposition | Compose Compiler Metrics, Layout Inspector, Composition Tracing |
| Memory / leaks | Android Studio Profiler, LeakCanary, heap dump |
| Main-thread blocking | StrictMode, ANR traces |
| Network | OkHttp logging (debug only), Profiler Network |
| Battery | Battery Historian, WorkManager constraints |

### 14.1 StrictMode (debug only)

```kotlin
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(
        StrictMode.ThreadPolicy.Builder()
            .detectDiskReads().detectDiskWrites().detectNetwork()
            .penaltyLog().build()
    )
    StrictMode.setVmPolicy(
        StrictMode.VmPolicy.Builder()
            .detectLeakedClosableObjects().detectActivityLeaks()
            .penaltyLog().build()
    )
}
```

### 14.2 Compose Compiler Metrics

Enable in `gradle.properties` to see which composables are skippable / restartable:

```properties
kotlin.compiler.compose.reportsDestination=build/compose-metrics
kotlin.compiler.compose.metricsDestination=build/compose-metrics
```

Fix non-skippable composables in hot paths first.

### 14.3 Benchmark rules

- Run benchmarks on a real device, release build, with the device plugged in and cooled.
- Warm up, run 3+ times, report median.
- Do not benchmark in an emulator for absolute numbers — use it only for relative comparisons.

## 15. Common Anti-Patterns — Do Not Do These

| Anti-pattern | Why it hurts | Fix |
|---|---|---|
| `notifyDataSetChanged()` | Rebinds everything | `ListAdapter` + `DiffUtil` |
| `Column` + `verticalScroll` for long list | Composes all items | `LazyColumn` |
| Collecting Flow in `LaunchedEffect` + nested collect | Leaks, double work | Single collector, `repeatOnLifecycle` |
| `GlobalScope.launch` | Leaks, untestable | `viewModelScope` / `lifecycleScope` |
| Network / DB on Main | ANR, jank | `Dispatchers.IO` / `suspend` |
| `Thread.sleep` / busy loop | Blocks thread | `delay`, `withTimeout` |
| Creating objects in `onDraw` / bind | GC, jank | Reuse, hoist |
| `List.contains` in loop | O(n^2) | `HashSet` |
| Sorting in getter / Composable | Re-sorts every recomposition | Sort once, cache |
| String `+` in loop | Many allocations | `buildString` |
| Regex created per call | Recompiles | `private val` Regex |
| Reflection in hot path | Slow, breaks R8 | Codegen, sealed types |
| Unbounded cache | OOM / leak | `LruCache` with cap |
| `!!` / exception for flow | Crash, slow | Sealed result, early return |
| Fetch all + filter in memory | Wastes network / CPU | Server / DB filter + paging |
| Storing large JSON in DataStore | Slow read/write | DB / file |
| Broad `StateFlow` update for one field | Recomposes whole screen | Split state, `derivedStateOf` |
| New lambda per recomposition | Breaks skippability | Stable lambda / method ref |
| No `key` in Lazy list | Wrong reuse, extra work | `key = { it.id }` |
| Doing work in `Application.onCreate` | Slow startup | Lazy init, defer |

## 16. Code Review Checklist — Efficiency

Use this checklist on every PR that touches hot paths, lists, or startup.

### Language
- [ ] No O(n^2) patterns, no repeated `contains` / `indexOf` in loops
- [ ] No allocation in `onDraw`, bind, or hot Composable
- [ ] No regex / reflection created per call
- [ ] No `String.format` / `+` in loops
- [ ] `val` over `var`, immutable exposure, no defensive copy per access

### Coroutines / Flow
- [ ] No blocking call on Main, no `runBlocking`, no `GlobalScope`
- [ ] Flow is shared with `stateIn` / `shareIn` if collected twice
- [ ] Search / filter uses `debounce` + `distinctUntilChanged` + `flatMapLatest`
- [ ] Work is cancelled when scope ends
- [ ] Parallel work uses `async` + bounded concurrency, not unbounded launch

### Collections
- [ ] Right collection for the job (Set for contains, Map for lookup)
- [ ] Sequence used for 3+ ops on large lists or early exit
- [ ] Pre-sized builders when size is known
- [ ] Sorted / filtered once, not in getter / Composable

### UI
- [ ] Lazy list with `key`, not `Column` + scroll for long lists
- [ ] `ListAdapter` + `DiffUtil`, not `notifyDataSetChanged`
- [ ] State hoisted to lowest owner, split composables, stable lambdas
- [ ] Images loaded at display size, with cache
- [ ] No heavy work in bind / Composable body

### I/O
- [ ] DB query indexed, explicit columns, transaction for bulk writes
- [ ] Network paginated, cached, debounced, cancelled when stale
- [ ] JSON parsed off Main with codegen serializer
- [ ] No N+1, no fetch-all-then-filter

### Build / Startup
- [ ] Nothing heavy in `Application.onCreate` that first frame does not need
- [ ] New dependency justified, no duplicate / unused dependency
- [ ] Release uses R8 + shrinkResources, keep rules narrow

## 17. Before / After Examples

### 17.1 List filtering

```kotlin
// BEFORE: O(n*m), intermediate lists, re-sorts every call
fun getVisible(items: List<Item>, blocked: List<String>): List<Item> {
    return items.filter { it.id !in blocked }.sortedBy { it.name }
}

// AFTER: O(n+m), single pass, sorted once by caller
private val blockedIds = blocked.toHashSet()
fun getVisible(items: List<Item>): List<Item> {
    return items.asSequence().filter { it.id !in blockedIds }.toList()
}
```

### 17.2 Search

```kotlin
// BEFORE: fires request per keystroke, never cancels stale
fun onQueryChange(q: String) {
    viewModelScope.launch { repo.search(q) }
}

// AFTER: debounce, distinct, cancel stale
private val query = MutableStateFlow("")

init {
    viewModelScope.launch {
        query
            .debounce(300)
            .distinctUntilChanged()
            .flatMapLatest { repo.search(it) }
            .collect { _uiState.value = it }
    }
}
```

### 17.3 Compose list item

```kotlin
// BEFORE: formats date + parses on every recomposition
@Composable
fun ItemRow(item: Item) {
    Text(text = SimpleDateFormat("MMM d", Locale.US).format(item.date))
}

// AFTER: format once in mapper / ViewModel
@Composable
fun ItemRow(ui: ItemUiState) {
    Text(text = ui.formattedDate)
}
```

### 17.4 Image / bind work

```kotlin
// BEFORE: allocates + decodes in bind
override fun onBindViewHolder(holder: VH, pos: Int) {
    val bitmap = BitmapFactory.decodeFile(items[pos].path)
    holder.image.setImageBitmap(bitmap)
}

// AFTER: async loader, sized, cached
override fun onBindViewHolder(holder: VH, pos: Int) {
    holder.image.load(items[pos].path) {
        size(200, 200)
        crossfade(true)
    }
}
```

### 17.5 StateFlow update

```kotlin
// BEFORE: copies whole list for one toggle, recomposes all
_uiState.value = _uiState.value.copy(items = items.map { it.copy(selected = it.id == id) })

// AFTER: keep selection separate from list
_uiState.value = _uiState.value.copy(selectedId = id)
```

## 18. When to Stop Optimizing

Stop when:
- The metric meets the target and further gains are < 5% or not user-visible.
- The code is becoming hard to read for a marginal gain.
- You are optimizing a path the user rarely hits.

Prefer to spend the next effort on:
- Correctness, tests, and accessibility
- A feature that removes work entirely (e.g., not fetching data the user never sees)
- Deleting code — the fastest code is code that does not run.

## 19. Prompt Template for Using This Skill

When asking for help with this skill, include:

```text
Goal: [startup / scroll / list / search / memory / build]
Screen / flow: [e.g., Home feed -> Detail]
Metric: [e.g., p95 frame time, cold start]
Device / data: [e.g., mid-range, 2000 items]
Current code: [paste minimal repro]
Profile result: [top 3 hotspots if known]
Constraints: [must keep API / must not break X]
```

If no profile result exists, the first step is to profile, not to rewrite.

## 20. Quick Reference — Default Choices

- List: `List` / `ArrayList`
- Set for contains: `HashSet`
- Map for lookup: `HashMap`
- Queue: `ArrayDeque`
- UI state: `StateFlow` + immutable `data class`
- Events: `SharedFlow` / `Channel`
- One-shot: `suspend` fun
- CPU: `Dispatchers.Default`
- I/O: `Dispatchers.IO`
- List UI: `LazyColumn` + `key = { it.id }` + `DiffUtil`
- Images: Coil / Glide, sized, cached
- JSON: `kotlinx.serialization` codegen
- DB: Room + `Flow` + index + transaction
- Network: OkHttp + cache + pagination + debounce
- Startup: lazy init + Baseline Profile + R8

---

**Rule of thumb:** If you cannot name the metric that improves and how you will measure it, do not optimize yet. Profile first.
