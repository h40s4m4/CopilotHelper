# PHP Development Standards

**For GitHub Copilot**: Read `.github/copilot-instructions.md`  
**For Humans**: See `detailed-docs/` folder  
**For Contributors**: Read `CONTRIBUTING.md` before adding rules

---

## 🚀 Quick Start

### For Copilot
**Single file to load**: `.github/copilot-instructions.md` (~400 lines)
- Contains ALL mandatory rules condensed
- Decision trees for quick decisions
- No examples, just rules

### For Developers (First Time)
**Day 1**: Core Standards
1. Read `README.md` (this file) - 10 min
2. Read `.github/copilot-instructions.md` - 15 min
3. Read `detailed-docs/core/CORE-01-php-standards.md` - 20 min

**Day 2**: Architecture & Security
4. Read `detailed-docs/core/CORE-05-architecture.md` - 30 min
5. Read `detailed-docs/core/CORE-06-security.md` - 20 min

**Day 3**: Patterns
6. Read `detailed-docs/spec/SPEC-02-dto-patterns.md` - 15 min
7. Read `detailed-docs/spec/SPEC-01-error-handling.md` - 15 min

**Total**: ~2 hours to master core concepts

### For Developers (Reference)
Browse `detailed-docs/` by category when needed

---

## 📁 Structure

```
CopilotPrompts/
│
├── .github/
│   └── copilot-instructions.md    ← Copilot reads this (condensed)
│
└── detailed-docs/                 ← Humans read this (complete)
    ├── core/                      Framework-agnostic rules
    │   ├── CORE-01-php-standards.md
    │   ├── CORE-02-exceptions.md
    │   ├── CORE-03-phpdoc.md
    │   ├── CORE-04-testing.md
    │   ├── CORE-05-architecture.md
    │   ├── CORE-06-security.md
    │   └── CORE-07-performance.md
    │
    ├── spec/                      Specialized patterns
    │   ├── SPEC-01-error-handling.md
    │   └── SPEC-02-dto-patterns.md
    │
    ├── docs/                      Documentation templates
    │   ├── DOCS-01-readme-templates.md
    │   ├── DOCS-02-code-patterns.md
    │   └── DOCS-03-design-decisions.md
    │
    └── framework/                 Framework-specific
        ├── FRAMEWORK-laravel.md
        └── FRAMEWORK-symfony.md
```

---

## 📚 Documentation Index

### Core Rules (Framework-Agnostic)
- **CORE-01-php-standards.md** - Base PHP rules (declare, types, naming)
- **CORE-02-exceptions.md** - When NOT to apply core rules
- **CORE-03-phpdoc.md** - Documentation standards
- **CORE-04-testing.md** - Testing guidelines (AAA pattern)
- **CORE-05-architecture.md** - Architecture patterns (Clean, Hexagonal)
- **CORE-06-security.md** - Security best practices (MANDATORY)
- **CORE-07-performance.md** - Performance optimization

### Specialized Patterns
- **SPEC-01-error-handling.md** - Exception hierarchy, logging, monitoring
- **SPEC-02-dto-patterns.md** - DTO patterns (Payload, Response)

### Documentation
- **DOCS-01-readme-templates.md** - README templates for features
- **DOCS-02-code-patterns.md** - 🆕 Common code patterns (CRUD, Auth, Validation)
- **DOCS-03-design-decisions.md** - 🆕 Why certain patterns over others

### Framework-Specific
- **FRAMEWORK-laravel.md** - Laravel conventions
- **FRAMEWORK-symfony.md** - Symfony conventions

---

## 🎯 Key Principles

1. **Clean Architecture** - Controller → UseCase → Service → Repository
2. **Security First** - Validate input, escape output, hash passwords
3. **Type Everything** - Use strict types, Type|null not ?Type
4. **Test Everything** - AAA pattern, 80% coverage minimum
5. **Performance Matters** - Prevent N+1, add indexes, optimize queries

---

## ⚠️ Critical Rules

- ✅ `declare(strict_types=1);` first line always
- ✅ `final readonly class` by default
- ✅ Controller injects UseCase (NEVER Service directly)
- ✅ UseCase contains business logic
- ✅ Service handles DB access only
- ❌ NEVER create .md files unless requested
- ❌ NEVER store plain passwords
- ❌ NEVER concatenate SQL strings
- ❌ NEVER expose entities directly

---

## 📖 Rules Quick Reference

**Priority Legend**: 🔴 HIGH (Always Apply) | 🟡 MEDIUM (Apply When Creating) | 🟢 LOW (Suggest Only)

### CORE-01: PHP Standards 🔴
- 🔴 [Strict Types](detailed-docs/core/CORE-01-php-standards.md#rule-1-strict-types-declaration) - `declare(strict_types=1)` first line always
- 🔴 [Class Structure](detailed-docs/core/CORE-01-php-standards.md#rule-2-class-structure) - `final readonly class` by default
- 🔴 [Import Organization](detailed-docs/core/CORE-01-php-standards.md#rule-3-import-organization) - Project first, external second
- 🔴 [Nullable Types](detailed-docs/core/CORE-01-php-standards.md#rule-4-nullable-types) - Type|null NOT ?Type
- 🔴 [Type Declarations](detailed-docs/core/CORE-01-php-standards.md#rule-5-type-declarations) - Type everything: params, returns, properties
- 🔴 [Naming Conventions](detailed-docs/core/CORE-01-php-standards.md#naming-conventions) - Controller, UseCase, Service patterns

### CORE-02: Exceptions to Rules 🔴
- 🔴 [NOT readonly](detailed-docs/core/CORE-02-exceptions.md) - Controller, Model, Job, Listener, Builder
- 🔴 [NOT final](detailed-docs/core/CORE-02-exceptions.md) - Abstract, Base classes
- 🟡 [When to Document](detailed-docs/core/CORE-02-exceptions.md) - Complex properties only
- 🔴 [Exception Handling](detailed-docs/core/CORE-02-exceptions.md) - Catch only when adding context

### CORE-03: PHPDoc 🟢
- 🟢 [What to Document](detailed-docs/core/CORE-03-phpdoc.md) - Classes, public methods, complex logic
- 🟢 [Format](detailed-docs/core/CORE-03-phpdoc.md) - Brief description + @param + @return
- 🟢 [Array Types](detailed-docs/core/CORE-03-phpdoc.md) - Use generics: `array<Type>`

### CORE-04: Testing 🟡
- 🟡 [AAA Pattern](detailed-docs/core/CORE-04-testing.md) - Arrange, Act, Assert with comments
- 🟡 [Naming](detailed-docs/core/CORE-04-testing.md) - `test_does_something_when_condition`
- 🟡 [Mocking](detailed-docs/core/CORE-04-testing.md) - Mock external dependencies
- 🟡 [Assertions](detailed-docs/core/CORE-04-testing.md) - One logical assertion per test

### CORE-05: Architecture 🔴
- 🔴 [Clean Architecture](detailed-docs/core/CORE-05-architecture.md) - Controller→UseCase→Service→Repository
- 🔴 [Layer Rules](detailed-docs/core/CORE-05-architecture.md) - Responsibilities per layer
- 🔴 [Service Layer](detailed-docs/core/CORE-05-architecture.md) - DB access + simple conversions
- 🔴 [UseCase Layer](detailed-docs/core/CORE-05-architecture.md) - Business logic + orchestration
- 🟡 [Mapper Classes](detailed-docs/core/CORE-05-architecture.md) - Complex transformations
- 🔴 [Repository Pattern](detailed-docs/core/CORE-05-architecture.md) - Database abstraction

### CORE-06: Security 🔴
- 🔴 [Input Validation](detailed-docs/core/CORE-06-security.md) - Validate all user inputs
- 🔴 [SQL Injection](detailed-docs/core/CORE-06-security.md) - Use ORM/QueryBuilder always
- 🔴 [XSS Prevention](detailed-docs/core/CORE-06-security.md) - Escape all output
- 🔴 [CSRF Protection](detailed-docs/core/CORE-06-security.md) - Token validation required
- 🔴 [Password Hashing](detailed-docs/core/CORE-06-security.md) - Use bcrypt/argon2
- 🔴 [API Authentication](detailed-docs/core/CORE-06-security.md) - JWT/OAuth implementation
- 🟡 [Rate Limiting](detailed-docs/core/CORE-06-security.md) - Limit requests per endpoint

### CORE-07: Performance 🟡
- 🔴 [N+1 Prevention](detailed-docs/core/CORE-07-performance.md) - Eager load relationships
- 🔴 [Query Optimization](detailed-docs/core/CORE-07-performance.md) - Select specific columns, add indexes
- 🔴 [Lazy vs Eager](detailed-docs/core/CORE-07-performance.md) - Choose based on usage
- 🔴 [Indexing](detailed-docs/core/CORE-07-performance.md) - Index foreign keys + WHERE/ORDER BY
- 🟡 [Memory Management](detailed-docs/core/CORE-07-performance.md) - Chunk large datasets
- 🟢 [Caching](detailed-docs/core/CORE-07-performance.md) - Suggest for expensive operations

### SPEC-01: Error Handling 🔴
- 🔴 [Exception Hierarchy](detailed-docs/spec/SPEC-01-error-handling.md) - Custom exceptions for each type
- 🔴 [Logging](detailed-docs/spec/SPEC-01-error-handling.md) - Use appropriate log levels
- 🔴 [User Messages](detailed-docs/spec/SPEC-01-error-handling.md) - Safe messages in production
- 🟡 [Monitoring](detailed-docs/spec/SPEC-01-error-handling.md) - Integrate Sentry/Bugsnag
- 🟡 [Retry Strategies](detailed-docs/spec/SPEC-01-error-handling.md) - For external services
- 🟡 [Circuit Breaker](detailed-docs/spec/SPEC-01-error-handling.md) - For critical services

### SPEC-02: DTO Patterns 🔴
- 🔴 [When to Use](detailed-docs/spec/SPEC-02-dto-patterns.md) - Between all layers
- 🔴 [Payload DTO](detailed-docs/spec/SPEC-02-dto-patterns.md) - Input from requests
- 🔴 [Response DTO](detailed-docs/spec/SPEC-02-dto-patterns.md) - Output to controllers
- 🔴 [Validation](detailed-docs/spec/SPEC-02-dto-patterns.md) - Format in DTO, business in UseCase
- 🟡 [Nested DTOs](detailed-docs/spec/SPEC-02-dto-patterns.md) - For complex structures
- 🟡 [Collections](detailed-docs/spec/SPEC-02-dto-patterns.md) - For lists with metadata

### DOCS: Common Patterns
- 💡 [CRUD Operations](detailed-docs/docs/DOCS-02-code-patterns.md) - Create, Update, Delete patterns
- 💡 [Authentication](detailed-docs/docs/DOCS-02-code-patterns.md) - Login, Register patterns
- 💡 [Validation](detailed-docs/docs/DOCS-02-code-patterns.md) - Email, Password validators
- 💡 [Transactions](detailed-docs/docs/DOCS-02-code-patterns.md) - Safe multi-operation patterns
- 💡 [Pagination](detailed-docs/docs/DOCS-02-code-patterns.md) - List with pagination
- 💡 [File Upload](detailed-docs/docs/DOCS-02-code-patterns.md) - Upload and validate files

### DOCS: Design Decisions
- 📖 [Type Hints](detailed-docs/docs/DOCS-03-design-decisions.md) - Why Type|null over ?Type
- 📖 [Architecture](detailed-docs/docs/DOCS-03-design-decisions.md) - When to use each
- 📖 [Security](detailed-docs/docs/DOCS-03-design-decisions.md) - Framework vs manual
- 📖 [Testing](detailed-docs/docs/DOCS-03-design-decisions.md) - Unit vs integration balance
- 📖 [Validation](detailed-docs/docs/DOCS-03-design-decisions.md) - Where to validate
- 📖 [Classes](detailed-docs/docs/DOCS-03-design-decisions.md) - Why final by default

---

## 🔧 Troubleshooting

### "Should this class be readonly?"
→ Check `detailed-docs/core/CORE-02-exceptions.md` - Classes NOT readonly

### "Should I add PHPDoc to this method?"
→ Check `detailed-docs/core/CORE-03-phpdoc.md` - What to document

### "Where does this logic belong?"
→ Check `detailed-docs/core/CORE-05-architecture.md` - Layer responsibilities

### "Is this secure enough?"
→ Check `detailed-docs/core/CORE-06-security.md` - Security checklist

### "How do I optimize this query?"
→ Check `detailed-docs/core/CORE-07-performance.md` - Performance patterns

### "Which DTO should I use?"
→ Check `detailed-docs/spec/SPEC-02-dto-patterns.md` - DTO decision tree

### "How should I handle this error?"
→ Check `detailed-docs/spec/SPEC-01-error-handling.md` - Exception hierarchy

### "What's the common pattern for this?"
→ Check `detailed-docs/docs/DOCS-02-code-patterns.md` - Ready-to-use patterns

### "Why this pattern over that one?"
→ Check `detailed-docs/docs/DOCS-03-design-decisions.md` - Tradeoffs explained

---

## 📞 Usage

### When Writing Code
→ Copilot reads `.github/copilot-instructions.md` automatically

### When Needing Details
→ Check `detailed-docs/` for comprehensive explanations

### When Onboarding
→ Read `detailed-docs/core/` files in order (01 → 07)

### When Contributing
→ Read `CONTRIBUTING.md` for guidelines on adding new rules

---

**Optimized for Copilot efficiency** 🚀
