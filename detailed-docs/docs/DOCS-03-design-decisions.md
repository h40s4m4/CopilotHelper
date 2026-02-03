# Design Decisions & Tradeoffs

**Purpose**: Understanding WHY certain patterns over others

---

## 🎯 Type Hints: Type|null vs ?Type

### Decision: Use Type|null

**Why**:
- ✅ Consistent with union types (string|int)
- ✅ More explicit and readable
- ✅ Follows PHP 8+ conventions
- ✅ Better for complex unions (string|int|null)

**Tradeoff**:
- ❌ More verbose than ?Type
- ❌ Older codebases might use ?Type

**Verdict**: Consistency wins. Use Type|null everywhere.

---

## 🏗️ Architecture: Clean vs Hexagonal

### Decision: Default to Clean Architecture

**Why**:
- ✅ Simpler to understand
- ✅ Sufficient for 90% of projects
- ✅ Clear layer separation
- ✅ Easier onboarding

**When to use Hexagonal**:
- Multiple input channels (REST, GraphQL, CLI, Events)
- Complex domain logic
- Need for ports/adapters abstraction

**Tradeoff**:
- Clean: Simple but less flexible
- Hexagonal: Flexible but more complex

**Verdict**: Start with Clean, migrate to Hexagonal if needed.

---

## 📦 DTOs: Value Objects vs Data Classes

### Decision: Use readonly DTOs for transport

**Why**:
- ✅ Immutable by default
- ✅ No setters means no mutation
- ✅ Thread-safe
- ✅ Clear intent: data transfer only

**When to use Value Objects**:
- Domain concepts (Email, Money, PhoneNumber)
- Need validation in constructor
- Need behavior methods (equals, format)

**Tradeoff**:
- DTOs: Transport only, no behavior
- Value Objects: Domain concepts, with behavior

**Verdict**: DTOs for transport, Value Objects for domain.

---

## 🔒 Security: Framework vs Manual

### Decision: Use framework security features

**Why**:
- ✅ Battle-tested
- ✅ Maintained by experts
- ✅ Less bugs
- ✅ Auto-updated

**When to go manual**:
- Framework doesn't support your case
- Performance-critical custom logic
- Specific compliance requirements

**Tradeoff**:
- Framework: Safe but less control
- Manual: Control but more responsibility

**Verdict**: Always use framework unless impossible.

---

## 🎭 Exceptions: Checked vs Unchecked

### Decision: Use unchecked (RuntimeException)

**Why PHP doesn't have checked exceptions**:
- PHP doesn't enforce catch
- All exceptions are runtime
- Focus on domain exceptions

**Pattern**:
```php
// ✅ Create specific domain exceptions
final class UserNotFoundException extends RuntimeException {}
final class InvalidEmailException extends RuntimeException {}

// ✅ Document what throws
/**
 * @throws UserNotFoundException
 */
public function findOrFail(int $id): User
```

**Verdict**: Use domain-specific RuntimeExceptions.

---

## 🔄 Events: Sync vs Async

### Decision: Default to sync, make async when needed

**Why**:
- ✅ Simpler to debug
- ✅ Immediate feedback
- ✅ Easier testing
- ✅ No queue infrastructure needed

**When to go async**:
- Long-running tasks (email, reports)
- External API calls
- Non-critical side effects

**Tradeoff**:
- Sync: Simple but blocks request
- Async: Fast but adds complexity

**Verdict**: Sync first, async when proven necessary.

---

## 📝 PHPDoc: Always vs Selective

### Decision: Selective documentation

**Why**:
- ✅ Type hints cover most cases
- ✅ Code should be self-documenting
- ✅ Less maintenance burden
- ✅ Focus on complex logic

**When to document**:
- Complex algorithms
- Non-obvious behavior
- Public APIs
- Framework extension points

**When NOT to document**:
- Simple getters/setters
- Self-explanatory methods
- Private methods (unless complex)

**Tradeoff**:
- Always: Complete but verbose
- Selective: Lean but might miss edge cases

**Verdict**: Document the "why", not the "what".

---

## 🧪 Testing: Unit vs Integration

### Decision: Both, but focus on integration

**Why**:
- ✅ Integration tests catch more bugs
- ✅ Test real behavior
- ✅ Less mocking needed
- ✅ More confidence in changes

**When to use Unit**:
- Complex algorithms
- Business logic in UseCases
- Edge cases and error paths

**When to use Integration**:
- Database interactions
- Service layer
- Controller flows

**Tradeoff**:
- Unit: Fast but isolated
- Integration: Slow but realistic

**Verdict**: 30% unit, 70% integration.

---

## 🗄️ Repository: Active Record vs Data Mapper

### Decision: Data Mapper (Repository pattern)

**Why**:
- ✅ Separates persistence from domain
- ✅ Easier to test (mockable)
- ✅ Cleaner domain models
- ✅ Follows Clean Architecture

**Tradeoff**:
- Active Record: Simple but couples domain to DB
- Data Mapper: Clean but more boilerplate

**Verdict**: Data Mapper for maintainability.

---

## 🎨 Naming: Verbose vs Concise

### Decision: Verbose and explicit

**Why**:
- ✅ Clear intent
- ✅ Self-documenting
- ✅ Better IDE autocomplete
- ✅ Easier to search

**Examples**:
```php
// ✅ Verbose
CreateUserCase
UpdateUserCase
DeleteUserCase

// ❌ Concise but unclear
UserCreator
UserUpdater
UserDeleter
```

**Tradeoff**:
- Verbose: Clear but longer
- Concise: Short but ambiguous

**Verdict**: Clarity over brevity.

---

## 🔢 IDs: Auto-increment vs UUID

### Decision: Context-dependent

**Use Auto-increment when**:
- Simple internal system
- Sequential IDs helpful
- Performance critical (indexes)

**Use UUID when**:
- Distributed systems
- Public-facing IDs
- Merge data from multiple sources
- Security through obscurity needed

**Tradeoff**:
- Auto-increment: Fast but predictable
- UUID: Unique but slower lookups

**Verdict**: Auto-increment for internal, UUID for public.

---

## 🔐 Passwords: bcrypt vs argon2

### Decision: argon2id if available, bcrypt otherwise

**Why**:
- ✅ argon2id: More secure against GPU attacks
- ✅ bcrypt: Well-tested, widely supported

**Pattern**:
```php
// ✅ Use best available
$algo = PASSWORD_ARGON2ID;
if (!defined('PASSWORD_ARGON2ID')) {
    $algo = PASSWORD_BCRYPT;
}
$hash = password_hash($password, $algo);
```

**Verdict**: argon2id > bcrypt > anything else.

---

## 📊 Caching: Redis vs Memcached

### Decision: Redis

**Why**:
- ✅ Persistence options
- ✅ More data structures
- ✅ Pub/sub support
- ✅ Can be used for queues

**When to use Memcached**:
- Pure caching needs
- Slightly faster for simple key-value
- Already in infrastructure

**Tradeoff**:
- Redis: Feature-rich but heavier
- Memcached: Fast but limited

**Verdict**: Redis for versatility.

---

## 🎯 Validation: DTO vs Service vs UseCase

### Decision: Three-layer validation

**Why each layer**:
```
DTO/FormRequest:
  - Type validation (string, int, email format)
  - Basic rules (required, min, max)
  - Framework-level validation

UseCase:
  - Business rules (email uniqueness)
  - Cross-field validation
  - Domain invariants

Domain Entity:
  - State validity
  - Invariant enforcement
```

**Verdict**: Validate at appropriate layer, never skip.

---

## 🔄 Transactions: Explicit vs Implicit

### Decision: Explicit at UseCase level

**Why**:
- ✅ Clear transaction boundaries
- ✅ Easier to reason about
- ✅ Better error handling
- ✅ Testable

**Pattern**:
```php
// ✅ Explicit
return $this->db->transaction(fn() => $this->doWork());

// ❌ Implicit (hidden in Service)
$this->service->createUserAndProfile($data);
```

**Verdict**: Explicit transactions in UseCases.

---

## 📦 Dependencies: Composer vs Vendor

### Decision: Use Composer packages over vendoring

**Why**:
- ✅ Automatic updates
- ✅ Dependency resolution
- ✅ Security patches
- ✅ Community support

**When to vendor**:
- Abandoned package you need to maintain
- Heavy modifications needed
- Compliance/audit requirements

**Verdict**: Composer first, vendor only when necessary.

---

## 🎨 Final vs Extensible

### Decision: Default to final

**Why**:
- ✅ Forces composition over inheritance
- ✅ Clearer intent
- ✅ Better performance (opcache)
- ✅ Prevents fragile base class problem

**When NOT final**:
- Abstract classes (by definition)
- Base classes designed for extension
- Framework requirements

**Tradeoff**:
- final: Safe but less flexible
- Extensible: Flexible but dangerous

**Verdict**: final by default, extensible by exception.

---

## 🎯 Summary Table

| Decision | Choice | Reason |
|----------|--------|--------|
| Type hints | Type\|null | Consistency |
| Architecture | Clean | Simplicity |
| DTOs | readonly | Immutability |
| Security | Framework | Safety |
| Exceptions | Domain-specific | Clarity |
| Events | Sync first | Simplicity |
| PHPDoc | Selective | Maintainability |
| Testing | 30/70 unit/integration | Coverage |
| Repository | Data Mapper | Separation |
| Naming | Verbose | Clarity |
| IDs | Context-dependent | Flexibility |
| Passwords | argon2id | Security |
| Caching | Redis | Versatility |
| Validation | Three-layer | Thoroughness |
| Transactions | Explicit | Control |
| Dependencies | Composer | Maintainability |
| Classes | final | Safety |

---

**These decisions balance pragmatism with best practices.**
