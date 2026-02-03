# DTO (Data Transfer Object) Patterns

**Target**: GitHub Copilot
**Priority**: MANDATORY - Implement ALL patterns

---

## WHEN TO USE DTOs (ALWAYS)

### Decision Tree
```
Transferring data between layers?
├─ YES → Use DTO
│   Inbound (Request → UseCase)?
│   ├─ YES → Payload DTO
│   │
│   Outbound (UseCase → Response)?
│   └─ YES → Response DTO
│
└─ NO → Use Entity/Value Object
```

**Rules**:
- ✅ ALWAYS for controller → use case communication
- ✅ ALWAYS for use case → controller communication
- ✅ ALWAYS for API requests/responses
- ❌ NEVER for internal domain logic

---

## PAYLOAD DTO (INPUT)

### Purpose
Transport validated data FROM request TO use case

### Structure (MANDATORY)
```php
<?php

declare(strict_types=1);

namespace App\DTO\Payload;

/**
 * Input DTO for creating a user.
 *
 * Transports validated data from HTTP request to CreateUserCase.
 */
final readonly class CreateUserPayload
{
    public function __construct(
        public string $name,
        public string $email,
        public string $password,
        public int $roleId
    ) {}
    
    /**
     * Create from array (validated request data).
     *
     * @param array{name: string, email: string, password: string, role_id: int} $data
     */
    public static function fromArray(array $data): self
    {
        return new self(
            name: $data['name'],
            email: $data['email'],
            password: $data['password'],
            roleId: $data['role_id']
        );
    }
    
    /**
     * Create from HTTP request (Laravel).
     */
    public static function fromRequest(Request $request): self
    {
        return self::fromArray($request->validated());
    }
    
    /**
     * Create from HTTP request (Symfony).
     */
    public static function fromSymfonyRequest(Request $request): self
    {
        return self::fromArray($request->request->all());
    }
}
```

**Rules**:
- ✅ `readonly` class
- ✅ Public properties
- ✅ Named constructor `fromArray()`
- ✅ Framework-specific factory methods
- ✅ Type everything
- ❌ NO setters
- ❌ NO business logic
- ❌ NO default values (use at call site)

---

## RESPONSE DTO (OUTPUT)

### Purpose
Transport data FROM use case TO controller/view

### Structure (MANDATORY)
```php
<?php

declare(strict_types=1);

namespace App\DTO\Response;

use App\Entity\User;

/**
 * Response DTO for user data.
 *
 * Contains immutable user data for API responses or view rendering.
 */
final readonly class UserResponse
{
    public function __construct(
        public int $id,
        public string $name,
        public string $email,
        public string $roleName,
        public string $createdAt
    ) {}
    
    /**
     * Create from User entity.
     */
    public static function fromEntity(User $user): self
    {
        return new self(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail(),
            roleName: $user->getRole()->getName(),
            createdAt: $user->getCreatedAt()->format('Y-m-d H:i:s')
        );
    }
    
    /**
     * Convert to array for JSON responses.
     *
     * @return array{id: int, name: string, email: string, role: string, created_at: string}
     */
    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'role' => $this->roleName,
            'created_at' => $this->createdAt,
        ];
    }
}
```

**Rules**:
- ✅ `readonly` class
- ✅ Public properties
- ✅ Factory method `fromEntity()`
- ✅ `toArray()` for JSON serialization
- ✅ Format data for presentation (dates, numbers)
- ❌ NO entity references in properties
- ❌ NO setters
- ❌ NO business logic

---

## VALIDATION IN DTOs (WHERE)

### Option 1: Framework Validation (PREFERRED)
```php
// ✅ Validate in FormRequest/Form before DTO creation
// Laravel
final class CreateUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'unique:users'],
            'password' => ['required', 'string', 'min:8'],
            'role_id' => ['required', 'exists:roles,id'],
        ];
    }
}

// Controller
public function store(CreateUserRequest $request): Response
{
    $payload = CreateUserPayload::fromRequest($request); // Already validated
    $user = $this->createUserCase->execute($payload);
    return response()->json($user);
}
```

### Option 2: DTO Constructor Validation
```php
// ✅ Simple type/format validation in DTO
final readonly class CreateUserPayload
{
    public function __construct(
        public string $name,
        public string $email,
        public string $password,
        public int $roleId
    ) {
        // Simple validation
        if (strlen($name) === 0) {
            throw new InvalidArgumentException('Name cannot be empty');
        }
        
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException('Invalid email format');
        }
        
        if (strlen($password) < 8) {
            throw new InvalidArgumentException('Password must be at least 8 characters');
        }
    }
}
```

### Option 3: Business Validation in Use Case
```php
// ✅ Business rules in use case (not DTO)
final readonly class CreateUserCase
{
    public function execute(CreateUserPayload $payload): UserResponse
    {
        // Business validation
        if ($this->userService->emailExists($payload->email)) {
            throw new EmailAlreadyExistsException($payload->email);
        }
        
        // Proceed
    }
}
```

**Decision Matrix**:
| Validation Type | Where |
|----------------|-------|
| Type checking | Constructor (done by PHP) |
| Format validation | Framework or DTO constructor |
| Business rules | Use Case |
| Database uniqueness | Use Case |

---

## NESTED DTOs

### When to Use
Complex objects with child collections or nested structures

### Structure
```php
<?php

declare(strict_types=1);

namespace App\DTO\Response;

/**
 * Response DTO for order with items.
 */
final readonly class OrderResponse
{
    /**
     * @param array<int, OrderItemResponse> $items
     */
    public function __construct(
        public int $id,
        public string $orderNumber,
        public float $total,
        public array $items
    ) {}
    
    public static function fromEntity(Order $order): self
    {
        return new self(
            id: $order->getId(),
            orderNumber: $order->getOrderNumber(),
            total: $order->getTotal(),
            items: array_map(
                fn(OrderItem $item) => OrderItemResponse::fromEntity($item),
                $order->getItems()->toArray()
            )
        );
    }
    
    /**
     * @return array{id: int, order_number: string, total: float, items: array<int, array>}
     */
    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'order_number' => $this->orderNumber,
            'total' => $this->total,
            'items' => array_map(
                fn(OrderItemResponse $item) => $item->toArray(),
                $this->items
            ),
        ];
    }
}

/**
 * Response DTO for order item.
 */
final readonly class OrderItemResponse
{
    public function __construct(
        public int $id,
        public string $productName,
        public int $quantity,
        public float $price
    ) {}
    
    public static function fromEntity(OrderItem $item): self
    {
        return new self(
            id: $item->getId(),
            productName: $item->getProduct()->getName(),
            quantity: $item->getQuantity(),
            price: $item->getPrice()
        );
    }
    
    /**
     * @return array{id: int, product_name: string, quantity: int, price: float}
     */
    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'product_name' => $this->productName,
            'quantity' => $this->quantity,
            'price' => $this->price,
        ];
    }
}
```

**Rules**:
- ✅ Create separate DTO for each nested object
- ✅ Type collections with `@param array<Type>`
- ✅ Map collections in `fromEntity()`
- ✅ Transform nested DTOs in `toArray()`

---

## COLLECTION DTOs

### When to Use
Multiple records of the same type

### Structure
```php
<?php

declare(strict_types=1);

namespace App\DTO\Response;

/**
 * Collection response for users list.
 */
final readonly class UserCollectionResponse
{
    /**
     * @param array<int, UserResponse> $users
     */
    public function __construct(
        public array $users,
        public int $total,
        public int $page,
        public int $perPage
    ) {}
    
    /**
     * @param array<int, User> $users
     */
    public static function fromEntities(
        array $users,
        int $total,
        int $page,
        int $perPage
    ): self {
        return new self(
            users: array_map(
                fn(User $user) => UserResponse::fromEntity($user),
                $users
            ),
            total: $total,
            page: $page,
            perPage: $perPage
        );
    }
    
    /**
     * @return array{data: array<int, array>, meta: array{total: int, page: int, per_page: int}}
     */
    public function toArray(): array
    {
        return [
            'data' => array_map(
                fn(UserResponse $user) => $user->toArray(),
                $this->users
            ),
            'meta' => [
                'total' => $this->total,
                'page' => $this->page,
                'per_page' => $this->perPage,
            ],
        ];
    }
}
```

**Rules**:
- ✅ Include pagination metadata
- ✅ Transform entities to DTOs in factory
- ✅ Provide `toArray()` with meta
- ✅ Type array items

---

## DTO TRANSFORMATION STRATEGIES

### Simple Transformation (in DTO)
```php
// ✅ For direct property mapping
final readonly class UserResponse
{
    public static function fromEntity(User $user): self
    {
        return new self(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail()
        );
    }
}
```

### Complex Transformation (use Mapper)
```php
// ✅ For complex logic, calculations, or enrichment
final readonly class UserMapper
{
    public function toDetailedResponse(User $user): UserDetailedResponse
    {
        return new UserDetailedResponse(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail(),
            role: $this->mapRole($user->getRole()),
            permissions: $this->calculatePermissions($user),
            statistics: $this->enrichStatistics($user),
            lastLogin: $this->formatLastLogin($user->getLastLoginAt())
        );
    }
    
    private function calculatePermissions(User $user): array
    {
        // Complex permission calculation
    }
}
```

**Decision**:
| Complexity | Strategy |
|-----------|----------|
| Direct mapping | DTO factory method |
| 1-2 calculations | DTO factory method |
| Multiple calculations | Mapper class |
| External data needed | Mapper class |
| Multiple output formats | Mapper class |

---

## DTO FACTORIES

### Purpose
Create DTOs from different sources

### Pattern
```php
final readonly class CreateUserPayload
{
    // From validated array
    public static function fromArray(array $data): self
    {
        return new self(/*...*/);
    }
    
    // From HTTP request
    public static function fromRequest(Request $request): self
    {
        return self::fromArray($request->validated());
    }
    
    // From command (CLI, Queue)
    public static function fromCommand(CreateUserCommand $command): self
    {
        return new self(
            name: $command->name,
            email: $command->email,
            password: $command->password,
            roleId: $command->roleId
        );
    }
    
    // From external API response
    public static function fromApiResponse(array $response): self
    {
        return new self(
            name: $response['full_name'],
            email: $response['email_address'],
            password: $response['password'],
            roleId: $response['role']['id']
        );
    }
}
```

**Rules**:
- ✅ Named constructors for different sources
- ✅ Descriptive method names
- ✅ Handle data transformation
- ✅ Validate in factories if needed

---

## COPILOT CHECKLIST

When creating DTOs:

1. ✅ USE Payload DTO for inbound data
2. ✅ USE Response DTO for outbound data
3. ✅ MAKE all DTOs `readonly`
4. ✅ USE public properties
5. ✅ CREATE factory methods (`fromEntity`, `fromArray`)
6. ✅ ADD `toArray()` for serialization
7. ✅ VALIDATE format in DTO or framework
8. ✅ VALIDATE business rules in Use Case
9. ✅ CREATE nested DTOs for complex structures
10. ✅ USE Mapper for complex transformations
11. ✅ TYPE all collections with generics
12. ✅ NO setters, NO business logic

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Architecture**: `../core/CORE-05-architecture.md`
- **Error handling**: `../spec/SPEC-01-error-handling.md`

---





