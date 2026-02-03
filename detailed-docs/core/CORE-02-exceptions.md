# PHP Standards - Exceptions to Core Rules

**Target Audience**: GitHub Copilot
**Purpose**: Define when NOT to apply core rules

---

## Classes NOT `readonly`

### Framework Controllers
**Why**: Controllers may have mutable state during request processing

```php
// ✅ VALID - Controller without readonly
final class UserController
{
    private array $middlewareStack = [];
    
    public function __construct(
        private readonly CreateUserCase $createUserCase
    ) {}
}
```

### ORM Models (Active Record Pattern)
**Why**: Models need mutable state for database interaction

```php
// ✅ VALID - Model without readonly
final class User extends Model
{
    protected $fillable = ['name', 'email'];
}
```

### Event Listeners & Message Handlers
**Why**: May accumulate state during processing

```php
// ✅ VALID - Listener without readonly
final class UserRegisteredListener
{
    private array $processedEvents = [];
    
    public function handle(UserRegistered $event): void
    {
        $this->processedEvents[] = $event;
        // ...
    }
}
```

### Job/Queue Classes
**Why**: Jobs may have mutable state during execution

```php
// ✅ VALID - Job without readonly
final class SendWelcomeEmail
{
    private int $attempts = 0;
    
    public function handle(): void
    {
        $this->attempts++;
        // ...
    }
}
```

### Builder/Fluent Classes
**Why**: Builders accumulate state through method chaining

```php
// ✅ VALID - Builder without readonly
final class QueryBuilder
{
    private array $conditions = [];
    private array $orders = [];
    
    public function where(string $field, mixed $value): self
    {
        $this->conditions[] = [$field, $value];
        return $this;
    }
    
    public function orderBy(string $field): self
    {
        $this->orders[] = $field;
        return $this;
    }
}
```

### Cache/Session Managers
**Why**: Manage mutable state by design

```php
// ✅ VALID - Manager without readonly
final class SessionManager
{
    private array $data = [];
    
    public function set(string $key, mixed $value): void
    {
        $this->data[$key] = $value;
    }
}
```

---

## Classes NOT `final`

### Abstract Classes
**Why**: Designed to be extended

```php
// ✅ VALID - Abstract without final
abstract class BaseController
{
    abstract protected function authorize(): bool;
}
```

### Framework Base Classes (When Extending)
**Why**: Framework expects them to be extended

```php
// ✅ VALID - Extending base classes
class Controller extends BaseController {}
class TestCase extends BaseTestCase {}
class Model extends BaseModel {}
```

### Plugin/Extension System Classes
**Why**: Designed for third-party extension

```php
// ✅ VALID - Extensible plugin class
abstract class Plugin
{
    abstract public function register(): void;
}
```

---

## When `final` SHOULD Be Used

```php
// ✅ ALL domain classes should be final
final readonly class CreateUserPayload {}
final readonly class UserService {}
final readonly class UserRepository {}
final class UserController {}

// ✅ ALL DTOs should be final readonly
final readonly class UserResponse {}
final readonly class CreateUserRequest {}

// ✅ ALL use cases should be final readonly
final readonly class CreateUserCase {}

// ✅ ALL value objects should be final readonly
final readonly class Email {}
final readonly class Money {}
```

---

## Properties That CAN Be Documented

While CORE-01 says "don't document properties", there are exceptions:

### Complex Property Types
```php
final readonly class Config
{
    /**
     * Service configuration with structure:
     * - 'timeout': int (seconds)
     * - 'retries': int (attempts)
     * - 'endpoints': array<string> (URLs)
     *
     * @var array<string, mixed>
     */
    public function __construct(
        public array $config
    ) {}
}
```

### Non-Obvious Behavior
```php
final readonly class Calculator
{
    /**
     * Precision for floating point operations.
     * Higher values = more accurate but slower.
     */
    public function __construct(
        public int $precision = 10
    ) {}
}
```

**Rule**: Only document properties when their purpose or structure isn't obvious from type and name.

---

## Methods That DON'T Need Documentation

### Simple Getters/Setters
```php
// ✅ NO documentation needed
public function getId(): int
{
    return $this->id;
}

public function getName(): string
{
    return $this->name;
}

public function setName(string $name): void
{
    $this->name = $name;
}
```

### Obvious CRUD Methods
```php
// ✅ NO documentation needed (obvious from name)
public function create(User $user): void
{
    $this->repository->save($user);
}

public function delete(int $id): void
{
    $this->repository->delete($id);
}
```

### Framework Magic Methods (when obvious)
```php
// ✅ NO documentation needed
public function __construct(
    private readonly UserRepository $repository
) {}

public function __toString(): string
{
    return $this->name;
}
```

---

## When to Catch Exceptions

### DON'T Catch (Let Propagate)
```php
// ✅ Let framework handle it
public function getUser(int $id): User
{
    return $this->repository->findOrFail($id);
}
```

### DO Catch (Transform or Add Context)
```php
// ✅ Catch to transform
public function getUser(int $id): User
{
    try {
        return $this->repository->findOrFail($id);
    } catch (ModelNotFoundException $e) {
        throw new UserNotFoundException($id);
    }
}

// ✅ Catch to add business context
public function processPayment(int $userId, int $amount): void
{
    try {
        $this->paymentGateway->charge($userId, $amount);
    } catch (GatewayException $e) {
        throw new PaymentFailedException(
            userId: $userId,
            amount: $amount,
            reason: $e->getMessage()
        );
    }
}
```

### DO Catch (Cleanup/Resource Management)
```php
// ✅ Catch for cleanup
public function processFile(string $path): void
{
    $handle = fopen($path, 'r');
    
    try {
        // Process file
    } finally {
        fclose($handle); // Always cleanup
    }
}
```

---

## Import Organization Edge Cases

### Same Namespace Classes
```php
// ✅ Import even if same namespace (for clarity)
namespace App\Services;

use App\Services\UserValidator; // Same namespace but import

final readonly class UserService
{
    public function __construct(
        private UserValidator $validator
    ) {}
}
```

### Global Functions/Constants
```php
// ✅ No import needed for global scope
$json = json_encode($data);
$date = new DateTime();
```

### Framework Facades/Helpers
```php
// Project imports
use App\Models\User;

// External imports  
use Illuminate\Support\Facades\Cache; // Facade
use Illuminate\Support\Facades\DB;

// ✅ Facades are external imports
```

---

## When NOT to Use Return Early

### Transaction/Resource Blocks
```php
// ✅ KEEP nested for clear transaction boundary
public function transfer(int $from, int $to, int $amount): void
{
    DB::transaction(function () use ($from, $to, $amount) {
        if ($this->hasBalance($from, $amount)) {
            $this->debit($from, $amount);
            $this->credit($to, $amount);
        }
    });
}
```

### Try-Catch with Finally
```php
// ✅ KEEP nested for finally block
public function process(): void
{
    $lock = $this->acquireLock();
    
    try {
        if ($this->canProcess()) {
            $this->doProcess();
        }
    } finally {
        $lock->release();
    }
}
```

---

## Array Type Documentation Special Cases

### Mixed Content Arrays
```php
/**
 * @param array{id: int, name: string, tags: array<string>} $data Structured array
 */
public function process(array $data): void

/**
 * @param array<int, string|int> $mixed Array with mixed value types
 */
public function handle(array $mixed): void
```

### Nested Arrays
```php
/**
 * @param array<string, array<int, User>> $groupedUsers Users grouped by role
 */
public function processGroups(array $groupedUsers): void
```

---

## COPILOT DECISION TREE

### Should this class be `final readonly`?
```
Is it a Controller? → NO readonly, YES final
Is it an ORM Model? → NO readonly, YES final (if possible)
Is it Abstract? → NO final
Is it a Builder/Fluent? → NO readonly
Is it a Job/Listener? → NO readonly
Otherwise → YES final readonly
```

### Should I document this property?
```
Is type + name enough to understand it? → NO documentation
Does it have complex structure? → YES document structure
Does it have non-obvious behavior? → YES document behavior
Otherwise → NO documentation
```

### Should I catch this exception?
```
Need to add business context? → YES catch and transform
Need to cleanup resources? → YES catch with finally
Just logging? → NO, let middleware handle
Don't know what to do with it? → NO, let it propagate
```

### Should I use return early?
```
Inside transaction block? → NO, keep nested
Inside try-finally? → NO, keep nested
Simple conditional? → YES, return early
Multiple guards? → YES, return early
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **PHPDoc rules**: `../core/CORE-03-phpdoc.md`
- **Testing guidelines**: `../core/CORE-04-testing.md`

---





