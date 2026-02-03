# PHP Code Standards - Core Rules

**Target Audience**: GitHub Copilot + Developers
**Priority**: HIGHEST - These rules apply to ALL PHP code

---

## ⚠️ IMPORTANT: Do NOT Create .md Files

When implementing code, **DO NOT** automatically create markdown documentation files.

- ✅ Create code files (.php, .js, etc.)
- ❌ DON'T create .md files unless explicitly requested

---

## MANDATORY RULES (Apply Always)

### Rule 1: Strict Types Declaration
```php
<?php

declare(strict_types=1);
```
- **Position**: First line after opening PHP tag
- **No exceptions**

### Rule 2: Class Structure
```php
final readonly class ClassName
{
    // 1. Constants
    // 2. Properties
    // 3. Constructor
    // 4. Public methods
    // 5. Protected methods
    // 6. Private methods
}
```

**Class modifiers**:
- Default: `final readonly`
- See CORE-02-exceptions.md for cases where `readonly` or `final` don't apply

### Rule 3: Import Organization
```php
// Project imports (alphabetically sorted)
use App\Services\UserService;
use App\UseCases\CreateUserCase;

// External imports (alphabetically sorted)
use Psr\Log\LoggerInterface;
use Symfony\Component\HttpFoundation\Response;
```

**Project imports**: Everything under your project's root namespace (e.g., `App\`, `Domain\`, `Infrastructure\`)
**External imports**: Framework code, vendor packages, PSR interfaces

### Rule 4: Nullable Types
```php
// ✅ CORRECT
private string|null $name;
public function find(int $id): User|null

// ❌ WRONG
private ?string $name;
public function find(int $id): ?User
```
- Always use union syntax: `Type|null`
- Never use short syntax: `?Type`

### Rule 5: Type Declarations
```php
// ✅ ALL parameters and returns MUST have types
public function calculate(int $amount, float $tax): float

// ❌ NO untyped parameters or returns
public function calculate($amount, $tax)
```

### Rule 6: Array Type Documentation
```php
/**
 * @param array<int, User> $users Numeric indexed array
 * @param array<string, mixed> $config Associative array
 * @return array<string> String array
 */
public function process(array $users, array $config): array
```
- Always specify generic types: `array<key, value>`
- For simple arrays: `array<value>`

---

## NAMING CONVENTIONS

### Classes
| Type | Pattern | Example |
|------|---------|---------|
| Controller | `[Name]Controller` | `UserController` |
| UseCase | `[Action][Name]Case` | `CreateUserCase` |
| Service | `[Name]Service` | `UserService` |
| Repository | `[Name]Repository` | `UserRepository` |
| DTO (Request) | `[Action][Name]Payload` | `CreateUserPayload` |
| DTO (Response) | `[Action][Name]Response` | `GetUserResponse` |
| Exception | `[Context]Exception` | `ResourceNotFoundException` |
| Interface | `[Name]Interface` | `UserServiceInterface` |
| Trait | `[Capability]Trait` | `TimestampableTrait` |
| Enum | `[Name]Enum` or `[Name]` | `UserStatus` or `Status` |

### Methods
- `camelCase` for all methods
- Descriptive names (avoid abbreviations)
```php
// ✅ GOOD
public function calculateMonthlyTotal(): float
public function findActiveUsersByRole(string $role): array

// ❌ BAD
public function calc(): float
public function getUsrs(): array
```

### Properties
- `camelCase` for properties
- Descriptive names
```php
// ✅ GOOD
private int $userId;
private string $emailAddress;

// ❌ BAD
private int $uid;
private string $email_address;
```

---

## DESIGN PATTERNS

### Pattern 1: Dependency Injection
```php
// ✅ INJECT dependencies via constructor
final readonly class UserService
{
    public function __construct(
        private UserRepository $repository,
        private LoggerInterface $logger
    ) {}
}

// ❌ NEVER instantiate inside
final readonly class UserService
{
    public function getUsers(): array
    {
        $repository = new UserRepository(); // WRONG
        return $repository->findAll();
    }
}
```

### Pattern 2: Return Early
```php
// ✅ REDUCE nesting with early returns
public function process(Order $order): string
{
    if (!$order->isValid()) {
        return 'Invalid order';
    }
    
    if (!$order->hasStock()) {
        return 'No stock';
    }
    
    return 'Order processed';
}

// ❌ AVOID deep nesting
public function process(Order $order): string
{
    if ($order->isValid()) {
        if ($order->hasStock()) {
            return 'Order processed';
        } else {
            return 'No stock';
        }
    } else {
        return 'Invalid order';
    }
}
```

### Pattern 3: Single Responsibility
```php
// ✅ ONE responsibility per class
final readonly class UserValidator
{
    public function validate(array $data): bool
    {
        // Only validation logic
    }
}

final readonly class UserCreator
{
    public function create(array $data): User
    {
        // Only creation logic
    }
}

// ❌ MULTIPLE responsibilities
final readonly class UserManager
{
    public function validateAndCreate(array $data): User
    {
        // Validation + Creation = TOO MUCH
    }
}
```

---

## EXCEPTION HANDLING

### Rule: Custom Exceptions
```php
// ✅ SPECIFIC exceptions with context
final class ResourceNotFoundException extends Exception
{
    public function __construct(string $resource, int $id)
    {
        parent::__construct("Resource '{$resource}' with ID {$id} not found");
    }
}

// Usage
if ($user === null) {
    throw new ResourceNotFoundException('User', $id);
}

// ❌ GENERIC exceptions without context
if ($user === null) {
    throw new Exception('Not found');
}
```

### Rule: Propagate by Default
```php
// ✅ LET exceptions propagate to global handler
public function getUser(int $id): User
{
    return $this->repository->findOrFail($id);
    // Exception propagates naturally
}

// ❌ DON'T catch everything
public function getUser(int $id): User|null
{
    try {
        return $this->repository->findOrFail($id);
    } catch (Exception $e) {
        return null; // Hides the real problem
    }
}

// ✅ ONLY catch when you need to transform
public function getUser(int $id): User
{
    try {
        return $this->repository->findOrFail($id);
    } catch (ModelNotFoundException $e) {
        throw new ResourceNotFoundException('User', $id);
    }
}
```

---

## CODE QUALITY RULES

### Rule: No Business Logic in Controllers
```php
// ✅ DELEGATE to UseCases/Services
final class UserController
{
    public function store(CreateUserRequest $request): Response
    {
        $payload = CreateUserPayload::fromRequest($request);
        $this->createUserCase->execute($payload);
        
        return new Response('Created', 201);
    }
}

// ❌ BUSINESS logic in controller
final class UserController
{
    public function store(Request $request): Response
    {
        $user = new User();
        $user->email = $request->get('email');
        
        if (User::where('email', $user->email)->exists()) {
            return new Response('Email exists', 400);
        }
        
        $user->password = bcrypt($request->get('password'));
        $user->save();
        
        Mail::to($user)->send(new WelcomeMail());
        
        return new Response('Created', 201);
    }
}
```

### Rule: No Direct DB Queries in Controllers/UseCases
```php
// ✅ USE repositories/services
final readonly class GetUserCase
{
    public function __construct(
        private UserRepository $repository
    ) {}
    
    public function execute(int $id): User
    {
        return $this->repository->findOrFail($id);
    }
}

// ❌ DIRECT queries
final readonly class GetUserCase
{
    public function execute(int $id): User
    {
        return DB::table('users')->find($id); // WRONG
    }
}
```

### Rule: Optimize Loops
```php
// ✅ EFFICIENT: Index lookup
$indexed = array_column($items, null, 'id');
foreach ($records as $record) {
    if (isset($indexed[$record['id']])) {
        // O(1) lookup
    }
}

// ❌ INEFFICIENT: Nested loops
foreach ($records as $record) {
    foreach ($items as $item) {
        if ($record['id'] === $item['id']) {
            // O(n²) complexity
        }
    }
}
```

---

## INLINE COMMENTS

### Rule: Comments End with Period
```php
// ✅ CORRECT
$total = $subtotal + $tax; // Calculate final total.

// ✅ CORRECT
// Check if user has admin permissions.
if ($user->isAdmin()) {
    // ...
}

// ❌ WRONG - Missing period
$total = $subtotal + $tax; // Calculate final total
```

---

## DOCUMENTATION

See `../core/CORE-03-phpdoc.md` for complete PHPDoc rules.

**Quick reference**:
- Document: Classes, public methods, complex methods, interfaces
- Don't document: Constants, properties, simple getters/setters
- Always use generic types for arrays: `array<int, string>`
- Always document exceptions with `@throws`

---

## VALIDATION & SECURITY

### Rule: Validate Input
```php
// ✅ VALIDATE before using
public function setEmail(string $email): void
{
    if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        throw new InvalidArgumentException('Invalid email');
    }
    $this->email = $email;
}

// ❌ NO validation
public function setEmail(string $email): void
{
    $this->email = $email;
}
```

### Rule: Use Prepared Statements
```php
// ✅ SAFE: Prepared statements (framework handles this)
$users = $repository->findByEmail($email);

// ❌ UNSAFE: String concatenation
$query = "SELECT * FROM users WHERE email = '" . $email . "'";
```

---

## COPILOT INSTRUCTIONS

When generating PHP code:

1. ✅ START with `declare(strict_types=1);`
2. ✅ USE `final readonly class` by default (check exceptions file)
3. ✅ ORGANIZE imports: project first, then external
4. ✅ TYPE everything: parameters, returns, properties
5. ✅ USE `Type|null` not `?Type`
6. ✅ INJECT dependencies via constructor
7. ✅ DELEGATE business logic to services/use cases
8. ✅ RETURN early to avoid nesting
9. ✅ CREATE specific exceptions with context
10. ✅ DOCUMENT with PHPDoc (see CORE-03-phpdoc.md)
11. ✅ VALIDATE all inputs
12. ✅ USE descriptive names (no abbreviations)

---

## MODERN PHP FEATURES

### Value Objects (PHP 8.0+)
```php
// ✅ Immutable value objects
final readonly class Email
{
    public function __construct(
        private string $value
    ) {
        if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException("Invalid email: {$value}");
        }
    }
    
    public function getValue(): string
    {
        return $this->value;
    }
    
    public function equals(Email $other): bool
    {
        return $this->value === $other->value;
    }
    
    public function __toString(): string
    {
        return $this->value;
    }
}

// Usage
$email = new Email('user@example.com');
$email->getValue(); // 'user@example.com'
```

**When to use**:
- ✅ Domain concepts (Email, Money, PhoneNumber)
- ✅ Need validation in constructor
- ✅ Need value comparison
- ❌ Simple primitives without logic

---

### Enums (PHP 8.1+)
```php
// ✅ Pure enum
enum UserStatus
{
    case ACTIVE;
    case INACTIVE;
    case SUSPENDED;
}

// ✅ Backed enum (with values)
enum UserRole: string
{
    case ADMIN = 'admin';
    case USER = 'user';
    case MODERATOR = 'moderator';
    
    public function label(): string
    {
        return match($this) {
            self::ADMIN => 'Administrator',
            self::USER => 'Regular User',
            self::MODERATOR => 'Moderator',
        };
    }
    
    public function permissions(): array
    {
        return match($this) {
            self::ADMIN => ['*'],
            self::MODERATOR => ['read', 'write', 'moderate'],
            self::USER => ['read'],
        };
    }
}

// Usage
$role = UserRole::ADMIN;
$role->value; // 'admin'
$role->label(); // 'Administrator'
$role->permissions(); // ['*']

// Type hint
public function authorize(UserRole $role): bool
{
    return in_array('write', $role->permissions());
}
```

**When to use**:
- ✅ Fixed set of values (status, role, type)
- ✅ Need type safety
- ✅ Need methods on values
- ❌ Values come from database (use constants)

---

### Attributes (PHP 8.0+)
```php
// ✅ Custom attribute
#[Attribute(Attribute::TARGET_CLASS)]
final readonly class Route
{
    public function __construct(
        public string $path,
        public string $method = 'GET'
    ) {}
}

// ✅ Using attribute
#[Route('/users', 'POST')]
final class CreateUserController
{
    // ...
}

// ✅ Built-in attributes
#[Deprecated('Use UserServiceV2 instead', since: '2.0')]
final class UserService
{
    // ...
}

#[Override]
public function execute(): void
{
    // Must override parent method
}
```

**When to use**:
- ✅ Metadata for classes/methods/properties
- ✅ Framework routing/validation
- ✅ Deprecation notices
- ❌ Complex logic (use regular code)

---

### Match Expressions (PHP 8.0+)
```php
// ✅ Match expression (strict comparison)
$message = match($status) {
    UserStatus::ACTIVE => 'User is active',
    UserStatus::INACTIVE => 'User is inactive',
    UserStatus::SUSPENDED => 'User is suspended',
};

// ✅ With default
$color = match($status) {
    UserStatus::ACTIVE => 'green',
    UserStatus::INACTIVE => 'gray',
    default => 'red',
};

// ✅ Multiple conditions
$category = match($age) {
    0, 1, 2 => 'infant',
    3, 4, 5 => 'child',
    default => 'other',
};

// ❌ Switch statement (use match instead)
switch($status) {
    case UserStatus::ACTIVE:
        $message = 'User is active';
        break;
    // ...
}
```

**Match vs Switch**:
- ✅ Match: Returns value, strict comparison, no fallthrough
- ❌ Switch: Requires break, loose comparison, verbose

---

### Collection Classes
```php
// ✅ Type-safe collection
/**
 * @template T
 */
final readonly class Collection
{
    /**
     * @param array<int, T> $items
     */
    public function __construct(
        private array $items
    ) {}
    
    /**
     * @return array<int, T>
     */
    public function all(): array
    {
        return $this->items;
    }
    
    public function count(): int
    {
        return count($this->items);
    }
    
    /**
     * @param callable(T): bool $callback
     * @return static<T>
     */
    public function filter(callable $callback): self
    {
        return new self(array_filter($this->items, $callback));
    }
    
    /**
     * @template U
     * @param callable(T): U $callback
     * @return Collection<U>
     */
    public function map(callable $callback): Collection
    {
        return new Collection(array_map($callback, $this->items));
    }
}

// Usage
$users = new Collection([
    new User('John'),
    new User('Jane'),
]);

$activeUsers = $users->filter(fn($u) => $u->isActive());
$names = $users->map(fn($u) => $u->getName());
```

**When to use**:
- ✅ Type-safe array operations
- ✅ Domain collections (UserCollection, OrderCollection)
- ✅ Need chainable methods
- ❌ Simple arrays (overkill)

---

## REFERENCES

- **Exceptions to rules**: `../core/CORE-02-exceptions.md`
- **PHPDoc standards**: `../core/CORE-03-phpdoc.md`
- **Testing guidelines**: `../core/CORE-04-testing.md`
- **Architecture**: `../core/CORE-05-architecture.md`
- **Security**: `../core/CORE-06-security.md`
- **Performance**: `../core/CORE-07-performance.md`
- **Error handling**: `../spec/SPEC-01-error-handling.md`
- **DTOs**: `../spec/SPEC-02-dto-patterns.md`
- **Framework specifics**: `../framework/FRAMEWORK-laravel.md`, `../framework/FRAMEWORK-symfony.md`

---





