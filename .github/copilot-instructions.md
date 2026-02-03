# Copilot Instructions - PHP Projects

🔴 ALWAYS = Auto-apply | 🟡 NEW CODE ONLY = Apply new, suggest refactor | 🟢 SUGGEST = Never auto

---

## ⚠️ NEVER AUTO-CREATE
❌ .md files | ❌ PHPDoc in refactors | ❌ Tests

---

## 🔴 ALWAYS APPLY

```php
<?php
declare(strict_types=1); // First line

// Types: ALL params/returns/properties
public function method(int $id, string|null $name): User|null // Type|null NOT ?Type

// Class: final readonly (except: Controller, Model, Job, Listener, Builder = NOT readonly | Abstract, Base = NOT final)
final readonly class UserService {
    public function __construct(private readonly UserRepository $repo) {} // Constructor promotion
}

// Imports: Project alphabetically, then external
use App\Services\UserService;
use Psr\Log\LoggerInterface;

// Naming: [Name]Controller | [Action][Name]Case | [Name]Service | [Name]Repository | [Action][Name]Payload | [Action][Name]Response

// Architecture: Controller → Payload → UseCase → Response → Controller
// Controller INJECT UseCase (NEVER Service) | UseCase INJECT Service | Service INJECT Repository
// Controller: Route/validate/DTO | UseCase: Business logic | Service: DB/conversions | Repository: Queries

// Security
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) throw new InvalidEmailException($email); // Validate input
$users = $repository->findByEmail($email); // ORM/QueryBuilder, NEVER concatenate SQL
$hash = password_hash($password, PASSWORD_ARGON2ID); // argon2id or bcrypt
echo htmlspecialchars($input, ENT_QUOTES, 'UTF-8'); // Escape output
// CSRF: Enable framework protection, include tokens in forms (stateful) | Use JWT/OAuth (stateless)
```

---

## 🟢 SUGGEST
PHPDoc on refactor | Tests on create | N+1: eager load | Cache expensive ops | Monitor exceptions

---

## DECISION TREES
Architecture: New? → Apply layers | Refactor? → Maintain layers
Security: Input? → Validate | DB? → ORM | Output? → Escape | Password? → Hash
PHPDoc: New/Refactor? → SUGGEST | Getter? → Skip
Tests: Requested? → Generate | Otherwise? → SUGGEST

**Scenarios**: New → Apply: types, naming, arch, security | Suggest: PHPDoc, tests | Refactor → Fix: types, arch, security | Suggest: PHPDoc, tests | Bug fix → Fix bug, security | Suggest: tests

---

## PATTERNS
Type|null NOT ?Type | match NOT switch | Property hooks (PHP 8.4+): get/set in properties | Enums for fixed values | Value Objects: validate in constructor | Events: dispatch from UseCase | DI: constructor injection | Early return: reduce nesting | Null safe: $user?->getProfile()?->getEmail() | Null coalesce: $name ?? 'Guest'

---

## ANTI-PATTERNS
God Object → Split | Anemic Model → Add behavior | Feature Envy → Move logic to owner

---

## REFERENCE

**DO NOT**: .md auto | PHPDoc refactor | Tests auto | Service in Controller | Business in Controller/Service | Raw SQL | SQL concat | Expose entities | ?Type | switch | Untyped | Trust input | Plain passwords | Log sensitive

**ALWAYS**: declare(strict_types=1) | Type all | Type|null | final readonly | Constructor promotion | Naming conventions | Layer separation | DTOs between layers | Validate input | ORM/QueryBuilder | Escape output | Hash passwords | Custom exceptions

**SUGGEST**: PHPDoc | Tests | Monitoring | Caching | Rate limiting | N+1 fix | Indexes

---

📚 **Detailed docs**: /detailed-docs/
