# Performance Optimization Guidelines

**Target**: GitHub Copilot
**Priority**: Apply ALL (except caching - suggest only)

---

## MANDATORY OPTIMIZATIONS

### Rule 1: N+1 Query Prevention (ALWAYS)
**Apply to**: ALL database queries with relationships

```php
// ❌ N+1 Problem
public function index(): array
{
    $users = $this->repository->findAll(); // 1 query
    
    foreach ($users as $user) {
        $user->getRole(); // N queries (one per user)
    }
    
    return $users;
}

// ✅ Eager Loading (Laravel)
public function index(): array
{
    return User::with('role')->get(); // 2 queries total
}

// ✅ Eager Loading (Symfony/Doctrine)
public function findAllWithRole(): array
{
    return $this->createQueryBuilder('u')
        ->leftJoin('u.role', 'r')
        ->addSelect('r')
        ->getQuery()
        ->getResult();
}

// ✅ Multiple relationships
$users = User::with(['role', 'posts', 'profile'])->get();

// ✅ Nested relationships
$users = User::with('posts.comments.author')->get();
```

**Detection**:
```php
// ✅ Enable query logging in dev
// Check for repeated similar queries
DB::listen(function ($query) {
    Log::debug($query->sql, $query->bindings);
});
```

**Rules**:
- ✅ ALWAYS use eager loading for relationships
- ✅ Profile queries in development
- ✅ Check query count in tests
- ❌ NEVER load relationships in loops

---

### Rule 2: Database Query Optimization (ALWAYS)

#### Select Only Needed Columns
```php
// ❌ Select all columns
$users = User::all();

// ✅ Select specific columns
$users = User::select(['id', 'name', 'email'])->get();

// ✅ Doctrine
$query = $this->createQueryBuilder('u')
    ->select('u.id', 'u.name', 'u.email')
    ->getQuery()
    ->getResult();
```

#### Use Indexes
```php
// ✅ Add indexes in migrations
Schema::table('users', function (Blueprint $table) {
    $table->index('email'); // Single column
    $table->index(['last_name', 'first_name']); // Composite
    $table->unique('username');
});

// ✅ Doctrine annotations
#[ORM\Table(name: 'users')]
#[ORM\Index(columns: ['email'])]
#[ORM\Index(columns: ['last_name', 'first_name'])]
final class User
```

#### Limit Results
```php
// ❌ Load all records
$users = User::all();

// ✅ Paginate
$users = User::paginate(20);

// ✅ Limit explicitly
$recentUsers = User::orderBy('created_at', 'desc')
    ->limit(10)
    ->get();

// ✅ Chunk large datasets
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        // Process
    }
});
```

#### Optimize Counting
```php
// ❌ Count loaded records
$users = User::all();
$count = $users->count(); // Loaded all into memory

// ✅ Database count
$count = User::count(); // Single COUNT query

// ✅ Exists check (faster than count)
if (User::where('email', $email)->exists()) {
    // Email taken
}
```

**Rules**:
- ✅ Select only needed columns
- ✅ Add indexes for filtered/sorted columns
- ✅ Paginate large datasets
- ✅ Use `exists()` instead of `count() > 0`
- ✅ Chunk when processing large datasets
- ❌ NEVER load all records without pagination

---

### Rule 3: Lazy Loading vs Eager Loading (ALWAYS DECIDE)

```php
// ✅ Eager Loading: When you KNOW you need the relationship
public function index(): Collection
{
    // Will display user's role for each user
    return User::with('role')->get();
}

// ✅ Lazy Loading: When relationship MIGHT not be needed
public function show(int $id): User
{
    // Role loaded only if accessed
    return User::findOrFail($id);
}

// ✅ Conditional Eager Loading
public function index(bool $includeRole): Collection
{
    $query = User::query();
    
    if ($includeRole) {
        $query->with('role');
    }
    
    return $query->get();
}
```

**Decision Tree**:
```
Will I access this relationship?
├─ YES, for all records → Eager load
├─ YES, for some records → Lazy load
├─ MAYBE → Lazy load
└─ NO → Don't load
```

---

### Rule 4: Indexing Guidelines (ALWAYS APPLY)

#### When to Add Index
```php
// ✅ Index these columns:
- Foreign keys
- WHERE clause columns
- ORDER BY columns
- JOIN columns
- UNIQUE constraints
- Frequently searched columns

// ❌ Don't index:
- Small tables (< 1000 rows)
- Columns with low cardinality (few unique values)
- Frequently updated columns
- Large text columns
```

#### Index Types
```php
// ✅ Single column index
$table->index('email');

// ✅ Composite index (order matters!)
$table->index(['user_id', 'created_at']);
// Good for: WHERE user_id = ? AND created_at > ?
// Good for: WHERE user_id = ?
// Bad for: WHERE created_at > ? (use first column)

// ✅ Unique index
$table->unique('username');

// ✅ Full-text index (for search)
$table->fullText(['title', 'content']);
```

**Rules**:
- ✅ Index foreign keys
- ✅ Index columns in WHERE/ORDER BY
- ✅ Composite index: most selective first
- ✅ Monitor query performance
- ❌ Don't over-index (slows writes)

---

### Rule 5: Memory Management (ALWAYS)

```php
// ❌ Memory leak: Loading all records
public function process(): void
{
    $users = User::all(); // Loads all into memory
    
    foreach ($users as $user) {
        $this->processUser($user);
    }
}

// ✅ Chunk to control memory
public function process(): void
{
    User::chunk(100, function ($users) {
        foreach ($users as $user) {
            $this->processUser($user);
        }
    });
}

// ✅ Lazy collections (Laravel 6+)
public function process(): void
{
    User::cursor()->each(function ($user) {
        $this->processUser($user);
    });
}

// ✅ Generator for large datasets
public function getUsersGenerator(): Generator
{
    $offset = 0;
    $limit = 100;
    
    do {
        $users = User::skip($offset)->take($limit)->get();
        
        foreach ($users as $user) {
            yield $user;
        }
        
        $offset += $limit;
    } while ($users->count() === $limit);
}
```

**Rules**:
- ✅ Use chunking for large datasets
- ✅ Use lazy collections/cursors
- ✅ Use generators for streaming
- ✅ Unset variables in loops if large
- ❌ NEVER load entire table into memory

---

### Rule 6: Profiling Techniques (ALWAYS IN DEV)

```php
// ✅ Query logging
DB::enableQueryLog();
// ... run operations
dd(DB::getQueryLog());

// ✅ Measure execution time
$start = microtime(true);
$result = $this->heavyOperation();
$duration = microtime(true) - $start;
Log::info("Operation took {$duration}s");

// ✅ Memory usage
$memBefore = memory_get_usage();
$result = $this->operation();
$memAfter = memory_get_usage();
$memUsed = ($memAfter - $memBefore) / 1024 / 1024; // MB
Log::info("Memory used: {$memUsed}MB");

// ✅ Laravel Debugbar (dev)
// composer require barryvdh/laravel-debugbar --dev

// ✅ Symfony Profiler (dev)
// Built-in, access /_profiler

// ✅ Blackfire/Xdebug profiling
```

**Rules**:
- ✅ Profile in development
- ✅ Monitor query count
- ✅ Track execution time
- ✅ Monitor memory usage
- ✅ Use profiling tools

---

## CACHING (SUGGEST, DON'T MANDATE)

### When to Suggest Caching
```
Is data frequently read?
├─ YES → Continue
│   Is data slow to compute/fetch?
│   ├─ YES → Continue
│   │   Does data change infrequently?
│   │   ├─ YES → ✅ Suggest caching
│   │   └─ NO → ⚠️ Consider short TTL cache
│   └─ NO → ❌ Don't cache (adds complexity)
└─ NO → ❌ Don't cache
```

### Cache Patterns (Suggest)
```php
// ✅ Suggest: Cache expensive queries
public function getStatistics(): array
{
    return Cache::remember('statistics', 3600, function () {
        return [
            'total_users' => User::count(),
            'active_users' => User::where('active', true)->count(),
            'total_posts' => Post::count(),
        ];
    });
}

// ✅ Suggest: Cache API responses
public function getExternalData(): array
{
    return Cache::remember('external_data', 600, function () {
        return $this->externalApi->fetchData();
    });
}

// ✅ Suggest: Cache computed values
public function getUserScore(User $user): int
{
    $key = "user_score:{$user->getId()}";
    
    return Cache::remember($key, 1800, function () use ($user) {
        return $this->scoreCalculator->calculate($user);
    });
}

// ✅ Remember to invalidate
public function updateUser(User $user): void
{
    $this->repository->save($user);
    
    // Invalidate related cache
    Cache::forget("user_score:{$user->getId()}");
}
```

### Cache Strategy Suggestions
```php
// For frequently accessed, rarely changed data
TTL: Long (hours/days)
Example: Site configuration, lookup tables

// For expensive computations
TTL: Medium (minutes/hours)
Example: Statistics, aggregations

// For external API calls
TTL: Short (minutes)
Example: Third-party data, weather

// For user-specific data
Pattern: Cache per user
Example: user:{id}:preferences
```

**Suggestion Rules**:
- ✅ Suggest cache for: Expensive queries, external APIs, computations
- ✅ Explain: TTL choice, invalidation strategy
- ✅ Warn: Cache complexity, stale data risk
- ❌ Don't mandate: Let developer decide
- ❌ Don't cache: Frequently changing data, simple queries

---

## QUERY OPTIMIZATION CHECKLIST

```php
// Before optimizing, measure:
1. [ ] How many queries are executed?
2. [ ] What's the execution time?
3. [ ] Are there N+1 queries?
4. [ ] Which queries are slowest?
5. [ ] What's the memory usage?

// Optimization order:
1. [ ] Fix N+1 queries (biggest impact)
2. [ ] Add missing indexes
3. [ ] Select only needed columns
4. [ ] Add pagination/limits
5. [ ] Consider eager loading
6. [ ] Optimize slow queries
7. [ ] Consider caching (last resort)
```

---

## COPILOT INSTRUCTIONS

When writing database code:

1. ✅ PREVENT N+1: Use eager loading for relationships
2. ✅ SELECT specific columns, not all
3. ✅ ADD indexes for WHERE/ORDER BY columns
4. ✅ PAGINATE large datasets
5. ✅ CHUNK when processing many records
6. ✅ USE `exists()` instead of `count() > 0`
7. ✅ PROFILE queries in development
8. ✅ MONITOR memory usage
9. ⚠️ SUGGEST caching for expensive operations (don't mandate)
10. ✅ EXPLAIN performance impact in comments

---

## COMMON ANTI-PATTERNS

```php
// ❌ Loading all, then filtering in PHP
$users = User::all();
$activeUsers = $users->filter(fn($u) => $u->active);

// ✅ Filter in database
$activeUsers = User::where('active', true)->get();

// ❌ Multiple queries in loop
foreach ($userIds as $id) {
    $user = User::find($id);
}

// ✅ Single query with whereIn
$users = User::whereIn('id', $userIds)->get();

// ❌ Count then get
if (User::count() > 0) {
    $users = User::all();
}

// ✅ Check existence, then get if needed
if (User::exists()) {
    $users = User::all();
}

// ❌ Updating in loop
foreach ($users as $user) {
    $user->update(['processed' => true]);
}

// ✅ Bulk update
User::whereIn('id', $userIds)->update(['processed' => true]);
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Architecture**: `../core/CORE-05-architecture.md`

---





