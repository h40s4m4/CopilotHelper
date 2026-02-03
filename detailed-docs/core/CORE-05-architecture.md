# Architecture Patterns & Layer Responsibilities

**Target**: GitHub Copilot
**Priority**: MANDATORY - Apply to all projects

---

## DECISION TREE

```
What am I building?
├─ CRUD + Business Logic? → Clean Architecture (PREFERRED)
├─ Complex Domain? → Hexagonal Architecture (with explanation)
├─ Read-heavy + Commands? → CQRS (evaluate first)
└─ Event-based? → Event-driven (combine with above)
```

---

## MANDATORY PATTERNS

### Pattern 1: Service Layer (ALWAYS)
**Purpose**: Database interactions + simple DTO conversions

```php
// ✅ ALWAYS implement
final readonly class UserService
{
    public function __construct(
        private UserRepository $repository
    ) {}
    
    // Database operations
    public function findById(int $id): User
    {
        return $this->repository->findOrFail($id);
    }
    
    // Simple DTO conversion (no business logic)
    public function toDTO(User $user): UserDTO
    {
        return new UserDTO(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail()
        );
    }
}
```

**Rules**:
- ✅ Database queries
- ✅ Simple transformations (Entity → DTO)
- ❌ NO business logic
- ❌ NO complex validations
- ❌ NO multiple entity coordination

---

### Pattern 2: Use Case Layer (ALWAYS)
**Purpose**: Business logic + orchestration

```php
// ✅ ALWAYS implement for business operations
final readonly class CreateUserCase
{
    public function __construct(
        private UserService $userService,
        private EmailValidator $emailValidator,
        private PasswordHasher $passwordHasher
    ) {}
    
    public function execute(CreateUserPayload $payload): UserResponse
    {
        // Business validation
        if ($this->userService->emailExists($payload->email)) {
            throw new EmailAlreadyExistsException($payload->email);
        }
        
        // Business logic
        $hashedPassword = $this->passwordHasher->hash($payload->password);
        
        // Coordinate services
        $user = $this->userService->create([
            'name' => $payload->name,
            'email' => $payload->email,
            'password' => $hashedPassword,
        ]);
        
        return UserResponse::fromEntity($user);
    }
}
```

**Rules**:
- ✅ Business logic
- ✅ Validations (beyond basic type checking)
- ✅ Orchestrate multiple services
- ✅ Transaction boundaries
- ❌ NO direct DB access
- ❌ NO HTTP concerns

---

### Pattern 3: Mapper Classes (When Needed)
**Purpose**: Complex transformations

```php
// ✅ Use when transformation is complex
final readonly class UserMapper
{
    public function toDetailedDTO(User $user): UserDetailedDTO
    {
        return new UserDetailedDTO(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail(),
            role: $this->mapRole($user->getRole()),
            permissions: $this->mapPermissions($user->getPermissions()),
            metadata: $this->enrichMetadata($user),
            statistics: $this->calculateStatistics($user)
        );
    }
    
    private function mapRole(Role $role): RoleDTO
    {
        // Complex mapping logic
    }
    
    private function enrichMetadata(User $user): array
    {
        // Complex enrichment
    }
}
```

**When to use Mapper instead of Service**:
- ❌ Simple: `Entity → DTO` → Use Service
- ✅ Complex: Multiple calculations → Use Mapper
- ✅ Enrichment: External data needed → Use Mapper
- ✅ Multiple formats: Same entity, different DTOs → Use Mapper

---

## PREFERRED: Clean Architecture

### Layer Structure (Mandatory)
```
src/
├── Domain/              # Business rules (framework-agnostic)
│   ├── Entity/         # Pure business objects
│   ├── ValueObject/    # Immutable values
│   ├── Exception/      # Domain exceptions
│   └── Repository/     # Repository interfaces
│
├── Application/         # Use cases (framework-agnostic)
│   ├── UseCase/        # Business operations
│   ├── DTO/            # Data transfer objects
│   │   ├── Payload/    # Input DTOs
│   │   └── Response/   # Output DTOs
│   └── Mapper/         # Complex transformations
│
└── Infrastructure/      # Framework & external dependencies
    ├── Persistence/    # Repository implementations
    │   └── Repository/ # Concrete repositories
    ├── Http/           # Controllers, Requests
    │   ├── Controller/
    │   └── Request/
    └── Service/        # External service integrations
```

### Layer Rules (MANDATORY)

#### Domain Layer
```php
// ✅ NO framework dependencies
// ✅ Pure PHP
// ✅ Business rules only

namespace Domain\Entity;

final class User
{
    public function __construct(
        private int $id,
        private string $name,
        private Email $email, // Value Object
        private Password $password // Value Object
    ) {}
    
    // Business rule
    public function canAccessResource(Resource $resource): bool
    {
        return $this->role->hasPermission($resource->getRequiredPermission());
    }
}
```

#### Application Layer
```php
// ✅ Use Domain entities
// ✅ NO framework dependencies (except DI)
// ✅ Orchestrate business logic

namespace Application\UseCase;

use Domain\Entity\User;
use Domain\Repository\UserRepositoryInterface;

final readonly class CreateUserCase
{
    public function __construct(
        private UserRepositoryInterface $repository
    ) {}
    
    public function execute(CreateUserPayload $payload): UserResponse
    {
        // Business logic here
    }
}
```

#### Infrastructure Layer
```php
// ✅ Framework dependencies allowed
// ✅ Implement Domain interfaces
// ✅ Adapt external services

namespace Infrastructure\Persistence\Repository;

use Domain\Entity\User;
use Domain\Repository\UserRepositoryInterface;

final class UserRepository implements UserRepositoryInterface
{
    // Framework-specific implementation
    public function save(User $user): void
    {
        // Use ORM/DBAL here
    }
}
```

### Dependency Direction (MANDATORY)
```
Infrastructure → Application → Domain
                              ↑
                         (depends on)
```

**Rules**:
- ✅ Domain depends on NOTHING
- ✅ Application depends on Domain only
- ✅ Infrastructure depends on both
- ❌ NEVER: Domain/Application → Infrastructure

---

## OPTIONAL: Hexagonal Architecture

**Use when**: Domain complexity is high, multiple adapters needed

### Requires Explanation First
Before implementing Hexagonal:
1. Explain WHY (complex domain, multiple input/output channels)
2. Show port/adapter separation
3. Demonstrate value over Clean Architecture

### Structure
```
src/
├── Core/               # Hexagon center (business logic)
│   ├── Domain/
│   ├── Port/          # Interfaces
│   │   ├── Input/     # Use case interfaces
│   │   └── Output/    # Repository/Service interfaces
│   └── UseCase/       # Port implementations
│
└── Adapter/            # Hexagon edges
    ├── Input/          # Controllers, CLI, Events
    │   ├── Http/
    │   ├── Console/
    │   └── Event/
    └── Output/         # Repositories, External services
        ├── Persistence/
        └── External/
```

### Example
```php
// Port (Interface)
namespace Core\Port\Input;

interface CreateUserPort
{
    public function create(CreateUserCommand $command): UserResponse;
}

// Core (Implementation)
namespace Core\UseCase;

final readonly class CreateUserUseCase implements CreateUserPort
{
    public function __construct(
        private UserRepositoryPort $repository // Output port
    ) {}
    
    public function create(CreateUserCommand $command): UserResponse
    {
        // Business logic
    }
}

// Adapter (Infrastructure)
namespace Adapter\Input\Http;

final class UserController
{
    public function __construct(
        private CreateUserPort $createUser // Input port
    ) {}
    
    public function store(Request $request): Response
    {
        return $this->createUser->create(
            CreateUserCommand::fromRequest($request)
        );
    }
}
```

---

## CQRS Pattern

**Evaluate first**: Only if read/write operations significantly differ

### When to Use
- ✅ Read operations >> Write operations (10:1 ratio)
- ✅ Different data models for read/write
- ✅ Complex reporting requirements
- ❌ Simple CRUD (overkill)

### Structure
```
Application/
├── Command/           # Write operations
│   ├── CreateUser/
│   │   ├── CreateUserCommand.php
│   │   └── CreateUserHandler.php
│   └── UpdateUser/
│       ├── UpdateUserCommand.php
│       └── UpdateUserHandler.php
│
└── Query/             # Read operations
    ├── GetUser/
    │   ├── GetUserQuery.php
    │   └── GetUserHandler.php
    └── ListUsers/
        ├── ListUsersQuery.php
        └── ListUsersHandler.php
```

### Example
```php
// Command (Write)
final readonly class CreateUserCommand
{
    public function __construct(
        public string $name,
        public string $email,
        public string $password
    ) {}
}

final readonly class CreateUserHandler
{
    public function handle(CreateUserCommand $command): void
    {
        // Write to DB, dispatch events
    }
}

// Query (Read)
final readonly class GetUserQuery
{
    public function __construct(
        public int $id
    ) {}
}

final readonly class GetUserHandler
{
    public function handle(GetUserQuery $query): UserReadModel
    {
        // Read from optimized read model
    }
}
```

---

## Event-Driven Architecture

**Combine with**: Clean Architecture or Hexagonal

### When to Use
- ✅ Asynchronous operations needed
- ✅ Decoupled modules required
- ✅ Audit trail important
- ✅ Multiple side effects per action

### Structure
```php
// Domain Event
final readonly class UserCreatedEvent
{
    public function __construct(
        public int $userId,
        public string $email,
        public DateTime $occurredAt
    ) {}
}

// Use Case dispatches event
final readonly class CreateUserCase
{
    public function __construct(
        private UserService $service,
        private EventDispatcher $events
    ) {}
    
    public function execute(CreateUserPayload $payload): UserResponse
    {
        $user = $this->service->create($payload);
        
        // Dispatch event
        $this->events->dispatch(
            new UserCreatedEvent(
                userId: $user->getId(),
                email: $user->getEmail(),
                occurredAt: new DateTime()
            )
        );
        
        return UserResponse::fromEntity($user);
    }
}

// Event Listener
final readonly class SendWelcomeEmailListener
{
    public function handle(UserCreatedEvent $event): void
    {
        // Send email asynchronously
    }
}
```

---

## Repository Pattern (MANDATORY)

### Interface (Domain/Application)
```php
namespace Domain\Repository;

use Domain\Entity\User;

interface UserRepositoryInterface
{
    public function findById(int $id): User|null;
    public function findByEmail(string $email): User|null;
    public function save(User $user): void;
    public function delete(User $user): void;
}
```

### Implementation (Infrastructure)
```php
namespace Infrastructure\Persistence\Repository;

use Domain\Entity\User;
use Domain\Repository\UserRepositoryInterface;

final class UserRepository implements UserRepositoryInterface
{
    public function __construct(
        private EntityManager $em // Or any ORM
    ) {}
    
    public function findById(int $id): User|null
    {
        return $this->em->find(User::class, $id);
    }
    
    public function save(User $user): void
    {
        $this->em->persist($user);
        $this->em->flush();
    }
}
```

**Rules**:
- ✅ Interface in Domain/Application
- ✅ Implementation in Infrastructure
- ✅ Return Domain entities
- ❌ NO query methods in Use Cases

---

## DECISION MATRIX

### Service vs Use Case?
| Scenario | Use |
|----------|-----|
| Fetch user by ID | Service |
| Simple Entity → DTO | Service |
| Create user with validation | Use Case |
| Update with business rules | Use Case |
| Coordinate multiple services | Use Case |
| Transaction needed | Use Case |

### Service vs Mapper?
| Transformation Complexity | Use |
|---------------------------|-----|
| Direct property mapping | Service |
| 1-2 calculations | Service |
| Multiple calculations | Mapper |
| External data enrichment | Mapper |
| Multiple output formats | Mapper |

### Architecture Choice?
| Project Type | Architecture |
|--------------|--------------|
| Standard CRUD app | Clean Architecture |
| Complex domain | Clean or Hexagonal |
| Multiple input channels | Hexagonal |
| Read-heavy with complex writes | Clean + CQRS |
| Microservices | Hexagonal + Events |

---

## COPILOT INSTRUCTIONS

When generating architecture:

1. ✅ ALWAYS create Service layer (DB + simple conversions)
2. ✅ ALWAYS create Use Case layer (business logic)
3. ✅ CREATE Mapper only if transformations are complex
4. ✅ DEFAULT to Clean Architecture
5. ✅ EXPLAIN before suggesting Hexagonal
6. ✅ EVALUATE before adding CQRS
7. ✅ USE Repository pattern always
8. ✅ KEEP Domain layer pure (no framework)
9. ✅ INJECT interfaces not implementations
10. ✅ DISPATCH events for side effects

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Error handling**: `../spec/SPEC-01-error-handling.md`
- **DTOs**: `../spec/SPEC-02-dto-patterns.md`

---





