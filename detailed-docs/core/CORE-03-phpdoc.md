# PHPDoc Documentation Standards

**Target Audience**: GitHub Copilot
**Priority**: Apply when documenting code

---

## DECISION TREE

### Should I document this element?

```
Is it a constant? → NO
Is it a property? → NO (unless complex, see CORE-02-exceptions.md)
Is it a simple getter/setter? → NO
Is it a class? → YES
Is it a public method? → YES
Is it a complex private/protected method? → YES
Is it an interface? → YES
Is it an interface method? → YES
```

---

## MANDATORY FORMAT RULES

1. ✅ NO emojis in PHPDoc
2. ✅ NO `@version` or `@package` tags
3. ✅ USE `PENDING` or `FIXME` not `TODO`
4. ✅ Inline comments end with period
5. ✅ Compact format (minimize blank lines)
6. ✅ Generic types for arrays: `array<key, value>`
7. ✅ Document ALL exceptions with `@throws`

---

## CLASS DOCUMENTATION

### Template
```php
/**
 * Brief class description (one line).
 *
 * Main methods summary:
 * - methodOne(): Brief description
 * - methodTwo(): Brief description
 * - methodThree(): Brief description
 */
final readonly class ClassName
{
    // ...
}
```

### Examples by Type

#### Service
```php
/**
 * Service for user account operations.
 *
 * Provides methods for user management including
 * authentication, profile updates, and account deletion.
 *
 * Main methods:
 * - authenticate(): Validates credentials and creates session
 * - updateProfile(): Updates user profile data
 * - deleteAccount(): Soft deletes user account
 */
final readonly class UserService
{
    // ...
}
```

#### Use Case
```php
/**
 * Use case for creating a new user account.
 *
 * Responsibilities:
 * - Validate email uniqueness
 * - Hash password securely
 * - Coordinate with UserService for persistence
 * - Dispatch UserCreated event
 */
final readonly class CreateUserCase
{
    // ...
}
```

#### Repository
```php
/**
 * Repository for User entity persistence.
 *
 * Handles all database operations for users including
 * queries, filtering, and relationship loading.
 */
final readonly class UserRepository
{
    // ...
}
```

#### DTO (Payload)
```php
/**
 * Input DTO for user creation.
 *
 * Transports validated data from request to CreateUserCase.
 * Supports creation from array or request object.
 */
final readonly class CreateUserPayload
{
    // ...
}
```

#### DTO (Response)
```php
/**
 * Response DTO for user data.
 *
 * Contains immutable user data for view rendering or API responses.
 */
final readonly class UserResponse
{
    // ...
}
```

#### Controller
```php
/**
 * Controller for user management.
 *
 * Routes:
 * - GET /users → index(): List all users
 * - GET /users/{id} → show(): Show user details
 * - POST /users → store(): Create new user
 * - PUT /users/{id} → update(): Update user
 * - DELETE /users/{id} → destroy(): Delete user
 */
final class UserController
{
    // ...
}
```

---

## METHOD DOCUMENTATION

### Full Template
```php
/**
 * Brief method description (one line).
 *
 * Additional details if needed:
 * - Complex logic explanation
 * - Special behavior notes
 * - Business rules applied
 *
 * @param TypeOne $paramOne Description of paramOne.
 * @param TypeTwo $paramTwo Description of paramTwo.
 *
 * @return ReturnType Description of return value.
 *
 * @throws ExceptionOne If condition X occurs.
 * @throws ExceptionTwo If condition Y occurs.
 */
public function methodName(TypeOne $paramOne, TypeTwo $paramTwo): ReturnType
{
    // ...
}
```

### Simple Method (No Extra Details Needed)
```php
/**
 * Finds user by ID or throws exception.
 *
 * @param int $id User ID.
 *
 * @return User Found user entity.
 *
 * @throws UserNotFoundException If user doesn't exist.
 */
public function findOrFail(int $id): User
{
    // ...
}
```

### Method with Complex Parameters
```php
/**
 * Creates multiple users from batch data.
 *
 * Each user entry must contain:
 * - name: string (required)
 * - email: string (required, unique)
 * - role: string (optional, default: 'user')
 *
 * @param array<int, array{name: string, email: string, role?: string}> $users User data array.
 *
 * @return array<int, User> Created user entities.
 *
 * @throws ValidationException If any user data is invalid.
 * @throws DuplicateEmailException If email already exists.
 */
public function createBatch(array $users): array
{
    // ...
}
```

### Method with Generic Arrays
```php
/**
 * Processes records and returns summary statistics.
 *
 * @param array<int, Record> $records Records to process (numeric indexed).
 * @param array<string, mixed> $options Processing options (associative).
 *
 * @return array{processed: int, failed: int, errors: array<string>} Processing summary.
 *
 * @throws InvalidArgumentException If options are invalid.
 */
public function process(array $records, array $options): array
{
    // ...
}
```

---

## INTERFACE DOCUMENTATION

### Interface Template
```php
/**
 * Interface for user authentication services.
 *
 * Defines methods required for implementing
 * a user authentication system.
 */
interface AuthServiceInterface
{
    /**
     * Authenticates user with credentials.
     *
     * @param string $email User email address.
     * @param string $password Plain text password.
     *
     * @return User Authenticated user entity.
     *
     * @throws InvalidCredentialsException If credentials are wrong.
     * @throws AccountLockedException If account is locked.
     */
    public function authenticate(string $email, string $password): User;
    
    /**
     * Validates authentication token.
     *
     * @param string $token JWT or session token.
     *
     * @return bool True if token is valid.
     */
    public function validateToken(string $token): bool;
}
```

---

## DON'T DOCUMENT THESE

### Simple Getters/Setters
```php
// ✅ NO PHPDoc needed (obvious)
public function getId(): int
{
    return $this->id;
}

public function getName(): string
{
    return $this->name;
}

public function setEmail(string $email): void
{
    $this->email = $email;
}
```

### Constants
```php
// ✅ NO PHPDoc needed (self-explanatory)
final class HttpStatus
{
    public const OK = 200;
    public const NOT_FOUND = 404;
    public const INTERNAL_ERROR = 500;
}
```

### Simple Properties
```php
// ✅ NO PHPDoc needed (type is clear)
final readonly class UserData
{
    public function __construct(
        public int $id,
        public string $name,
        public string $email,
    ) {}
}
```

---

## SPECIAL ANNOTATIONS

### @deprecated
```php
/**
 * Retrieves users from database.
 *
 * @deprecated This method will be removed in version 3.0.
 *             Use UserRepository::findAll() instead.
 *
 * @return array<int, User> User list.
 */
public function getUsers(): array
{
    // ...
}
```

### @internal
```php
/**
 * Processes internal cache cleanup.
 *
 * @internal This method is for internal use only.
 *
 * @param array<string> $keys Cache keys to clean.
 * @return void
 */
private function cleanupCache(array $keys): void
{
    // ...
}
```

### @inheritDoc
```php
/**
 * {@inheritDoc}
 */
public function execute(): void
{
    // Implementation
}
```

---

## INLINE COMMENTS

### Rule: Always End with Period
```php
// ✅ CORRECT
$total = $subtotal + $tax; // Calculate final amount including tax.

// ✅ CORRECT
// Verify user has required permissions.
if ($user->hasPermission('admin')) {
    // Process admin action.
}

// ❌ WRONG - Missing period
$total = $subtotal + $tax; // Calculate final amount
```

---

## ARRAY TYPE EXAMPLES

### Numeric Indexed Arrays
```php
/**
 * @param array<int, User> $users
 * @param array<int, string> $names
 * @return array<int, UserDTO>
 */
```

### Associative Arrays
```php
/**
 * @param array<string, mixed> $config
 * @param array<string, int> $counts
 * @return array<string, User>
 */
```

### Simple Arrays (Key Doesn't Matter)
```php
/**
 * @param array<string> $emails
 * @param array<User> $users
 * @return array<UserDTO>
 */
```

### Nested Arrays
```php
/**
 * @param array<string, array<int, User>> $usersByRole
 * @return array<int, array<string, mixed>>
 */
```

### Structured Arrays (Array Shapes)
```php
/**
 * @param array{id: int, name: string, email: string} $userData
 * @return array{success: bool, user: User, token: string}
 */
```

---

## EXAMPLES: GOOD vs BAD

### ❌ BAD: Vague Description
```php
/**
 * Validates data.
 *
 * @param array $data The data.
 * @return bool If valid.
 */
public function validate(array $data): bool
```

### ✅ GOOD: Specific Description
```php
/**
 * Validates user registration data against business rules.
 *
 * Checks:
 * - Email format and uniqueness
 * - Password strength (min 8 chars)
 * - Required fields presence
 *
 * @param array<string, mixed> $data User registration data.
 *
 * @return bool True if all validations pass.
 */
public function validate(array $data): bool
```

---

### ❌ BAD: Missing Exception Documentation
```php
/**
 * Finds user by ID.
 *
 * @param int $id User ID.
 * @return User User entity.
 */
public function findById(int $id): User
{
    if (!$user) {
        throw new NotFoundException();
    }
    return $user;
}
```

### ✅ GOOD: Complete Exception Documentation
```php
/**
 * Finds user by ID.
 *
 * @param int $id User ID.
 *
 * @return User User entity.
 *
 * @throws UserNotFoundException If user with given ID doesn't exist.
 */
public function findById(int $id): User
{
    if (!$user) {
        throw new UserNotFoundException($id);
    }
    return $user;
}
```

---

### ❌ BAD: Redundant Documentation
```php
/**
 * Gets the ID.
 *
 * @return int The ID.
 */
public function getId(): int
{
    return $this->id;
}
```

### ✅ GOOD: No Documentation (Obvious)
```php
// No PHPDoc needed - obvious from method name and return type
public function getId(): int
{
    return $this->id;
}
```

---

## COPILOT CHECKLIST

When documenting code:

1. ✅ Is it a class, public method, or complex method? → Document it
2. ✅ Is it a constant, property, or simple getter? → Don't document
3. ✅ Write specific description (avoid "processes", "handles" without context)
4. ✅ Use generic types for arrays: `array<key, value>`
5. ✅ Document ALL parameters with types and description
6. ✅ Document return value with type and description
7. ✅ Document ALL exceptions with `@throws` and condition
8. ✅ Add details only if they add value (complex logic, special behavior)
9. ✅ Use compact format (no unnecessary blank lines)
10. ✅ End inline comments with period

---

### Event Classes
```php
/**
 * Event dispatched when user is created.
 *
 * Listeners:
 * - SendWelcomeEmailListener: Sends welcome email
 * - NotifyAdminsListener: Notifies admins of new user
 */
final readonly class UserCreatedEvent
{
    public function __construct(
        public int $userId,
        public string $email,
        public DateTime $occurredAt
    ) {}
}
```

---

### Value Objects
```php
/**
 * Value object for email addresses.
 *
 * Ensures email is always valid format.
 * Immutable after construction.
 */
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
    
    /**
     * Check if this email equals another.
     *
     * @param Email $other Email to compare with.
     *
     * @return bool True if emails are equal.
     */
    public function equals(Email $other): bool
    {
        return $this->value === $other->value;
    }
}
```

---

### Enums
```php
/**
 * User role enum.
 *
 * Defines available user roles with their permissions.
 */
enum UserRole: string
{
    case ADMIN = 'admin';
    case USER = 'user';
    case MODERATOR = 'moderator';
    
    /**
     * Get human-readable label for role.
     *
     * @return string Role label.
     */
    public function label(): string
    {
        return match($this) {
            self::ADMIN => 'Administrator',
            self::USER => 'Regular User',
            self::MODERATOR => 'Moderator',
        };
    }
    
    /**
     * Get permissions for role.
     *
     * @return array<string> Array of permission names.
     */
    public function permissions(): array
    {
        return match($this) {
            self::ADMIN => ['*'],
            self::MODERATOR => ['read', 'write', 'moderate'],
            self::USER => ['read'],
        };
    }
}
```

---

### Mapper Classes
```php
/**
 * Mapper for User entity transformations.
 *
 * Handles complex transformations between User entity
 * and various DTO formats.
 */
final readonly class UserMapper
{
    /**
     * Transform User to detailed response DTO.
     *
     * Enriches user data with calculated statistics
     * and formatted metadata.
     *
     * @param User $user User entity to transform.
     *
     * @return UserDetailedResponse Detailed user DTO.
     */
    public function toDetailedResponse(User $user): UserDetailedResponse
    {
        // Complex transformation logic
    }
}
```

---

## COMPLEX RETURN TYPES

### Union Types
```php
/**
 * Find user by ID.
 *
 * @param int $id User ID.
 *
 * @return User|null User if found, null otherwise.
 */
public function find(int $id): User|null
```

### Intersection Types
```php
/**
 * Get object that is both Countable and Iterator.
 *
 * @return Countable&Iterator Object implementing both interfaces.
 */
public function getCollection(): Countable&Iterator
```

### Generic Collections
```php
/**
 * Filter users by criteria.
 *
 * @param array<string, mixed> $criteria Filter criteria.
 *
 * @return array<int, User> Filtered users.
 */
public function filter(array $criteria): array
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Exceptions**: `../core/CORE-02-exceptions.md`
- **Testing**: `../core/CORE-04-testing.md`
- **Architecture**: `../core/CORE-05-architecture.md`
- **DTOs**: `../spec/SPEC-02-dto-patterns.md`

---





