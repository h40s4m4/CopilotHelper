# README Documentation Templates

<!--suppress HtmlUnknownTarget, MarkdownUnresolvedFileReference -->

**Target**: GitHub Copilot
**Priority**: Use when documenting features/components

**Note**: This file contains templates with placeholder links (e.g., `./path-to-doc.md`). These are meant to be replaced with actual paths when using the templates in real projects. The unresolved link warnings are intentional and expected for template placeholders.

---

## FEATURE README TEMPLATE

### Purpose
Document a complete feature with all its components

### Structure
```markdown
# [Feature Name]

## Overview

Brief description of what this feature does and its business value.

---

## Architecture

### Components

| Component | Type | Responsibility |
|-----------|------|----------------|
| `UserController` | Controller | HTTP request handling |
| `CreateUserCase` | Use Case | Business logic orchestration |
| `UserService` | Service | Data access and simple transformations |
| `UserRepository` | Repository | Database operations |
| `CreateUserPayload` | DTO | Input data transport |
| `UserResponse` | DTO | Output data transport |

### Layer Diagram

```
Controller
    ↓ Payload
Use Case
    ↓ Entity
Service
    ↓ Entity
Repository
```

---

## Endpoints

| Method | Path | Description | Auth | Permissions |
|--------|------|-------------|------|-------------|
| GET | `/users` | List users | Yes | `users.view` |
| GET | `/users/{id}` | Show user | Yes | `users.view` |
| POST | `/users` | Create user | Yes | `users.create` |
| PUT | `/users/{id}` | Update user | Yes | `users.edit` |
| DELETE | `/users/{id}` | Delete user | Yes | `users.delete` |

---

## Request/Response Examples

### Create User

**Request**:
```json
POST /api/users
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "role_id": 2
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "role": "User",
    "created_at": " 10:30:00"
  }
}
```

**Error** (422 Validation Error):
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": {
      "email": ["Email already exists"]
    }
  }
}
```

---

## Business Rules

1. **Email Uniqueness**: Email must be unique across all users
2. **Password Strength**: Minimum 8 characters, must include uppercase, lowercase, and number
3. **Role Assignment**: Only admins can assign admin role
4. **Soft Delete**: Users are soft-deleted, not permanently removed

---

## Validation Rules

### CreateUserRequest

| Field | Rules | Description |
|-------|-------|-------------|
| `name` | required, string, max:255 | Full name |
| `email` | required, email, unique:users | Email address |
| `password` | required, string, min:8, confirmed | Password |
| `role_id` | required, exists:roles,id | Role ID |

---

## Security

- ✅ Input validation via FormRequest
- ✅ Password hashing with bcrypt
- ✅ CSRF protection enabled
- ✅ Rate limiting: 60 requests/minute
- ✅ Authentication required for all endpoints
- ✅ Permission-based authorization

---

## Testing

### Test Coverage

- ✅ Unit tests for Use Cases
- ✅ Integration tests for Services
- ✅ Feature tests for Controllers
- ✅ Coverage: 95%

### Running Tests

```bash
php artisan test --filter=User
```

---

## Database Schema

```sql
CREATE TABLE users (
    id BIGINT UNSIGNED PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role_id BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (role_id) REFERENCES roles(id)
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role_id ON users(role_id);
```

---

## Events

| Event | Trigger | Listeners |
|-------|---------|-----------|
| `UserCreated` | After user creation | `SendWelcomeEmail`, `NotifyAdmins` |
| `UserUpdated` | After user update | `ClearUserCache` |
| `UserDeleted` | After user deletion | `RevokeTokens`, `NotifyUser` |

---

## Dependencies

### External Packages

- None

### Internal Dependencies

- `RoleService` - For role validation
- `EmailService` - For welcome emails
- `CacheService` - For user data caching

---

## Performance Considerations

- ✅ Eager loading for `role` relationship
- ✅ Index on `email` column
- ✅ Pagination with 20 items per page
- ✅ Query cache for role lookups (1 hour)

---

## Known Limitations

1. Maximum 10,000 users per role (performance)
2. Email changes require re-verification
3. Cannot delete user with active sessions

---

## Future Improvements

- [ ] Two-factor authentication
- [ ] Social login integration
- [ ] User avatar upload
- [ ] Activity log

---

## Related Documentation

<!-- Replace these paths with actual documentation links -->
- [Authentication](./path-to-authentication-doc.md)
- [Roles & Permissions](./path-to-roles-doc.md)
- [API Documentation](./path-to-api-doc.md)

---

**Maintained By**: Backend Team
```

---

## USE CASE DOCUMENTATION TEMPLATE

```markdown
# [Use Case Name]

## Purpose

One-sentence description of what this use case does.

---

## Signature

```php
public function execute([Payload]Payload $payload): [Name]Response
```

---

## Input (Payload)

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | User's full name |
| `email` | string | Yes | User's email address |
| `password` | string | Yes | Plain password |

---

## Output (Response)

| Property | Type | Description |
|----------|------|-------------|
| `id` | int | User ID |
| `name` | string | User name |
| `email` | string | User email |
| `createdAt` | string | Creation timestamp |

---

## Business Logic

1. Validate email doesn't exist
2. Hash password with bcrypt
3. Create user in database
4. Assign default role
5. Dispatch UserCreated event
6. Return user response

---

## Validations

- ✅ Email format (done in Payload/FormRequest)
- ✅ Email uniqueness (business rule)
- ✅ Password strength (done in FormRequest)
- ✅ Role exists (done in Service)

---

## Exceptions

| Exception | When | HTTP Status |
|-----------|------|-------------|
| `EmailAlreadyExistsException` | Email is taken | 409 |
| `InvalidRoleException` | Role doesn't exist | 422 |
| `DatabaseException` | DB error | 500 |

---

## Side Effects

- ✅ Creates user record in database
- ✅ Dispatches `UserCreated` event
- ✅ Sends welcome email (async)
- ✅ Logs user creation

---

## Example Usage

```php
$payload = new CreateUserPayload(
    name: 'John Doe',
    email: 'john@example.com',
    password: 'SecurePass123',
    roleId: 2
);

$response = $this->createUserCase->execute($payload);

// $response->id === 1
// $response->name === 'John Doe'
```

---

## Tests

- ✅ `test_creates_user_with_valid_data()`
- ✅ `test_throws_exception_when_email_exists()`
- ✅ `test_hashes_password_before_storing()`
- ✅ `test_dispatches_user_created_event()`

---

**File**: `App\UseCase\CreateUserCase`
**Created**: 
**Last Modified**: 
```

---

## CONTROLLER DOCUMENTATION TEMPLATE

```markdown
# [Controller Name]

## Purpose

Brief description of what this controller manages.

---

## Routes

| Method | Path | Action | Description |
|--------|------|--------|-------------|
| GET | `/resource` | `index()` | List resources |
| GET | `/resource/create` | `create()` | Show create form |
| POST | `/resource` | `store()` | Store resource |
| GET | `/resource/{id}` | `show()` | Show resource |
| GET | `/resource/{id}/edit` | `edit()` | Show edit form |
| PUT | `/resource/{id}` | `update()` | Update resource |
| DELETE | `/resource/{id}` | `destroy()` | Delete resource |

---

## Dependencies

| Dependency | Purpose |
|------------|---------|
| `CreateUserCase` | Business logic for creation |
| `UpdateUserCase` | Business logic for updates |
| `DeleteUserCase` | Business logic for deletion |

---

## Middleware

- `auth` - Requires authentication
- `verified` - Requires email verification
- `throttle:60,1` - Rate limiting

---

## Permissions

| Action | Permission Required |
|--------|-------------------|
| `index()` | `users.view` |
| `store()` | `users.create` |
| `update()` | `users.edit` |
| `destroy()` | `users.delete` |

---

## Request Validation

### StoreUserRequest

Validates user creation data. See [Validation Rules](#validation-rules).

### UpdateUserRequest

Validates user update data. See [Validation Rules](#validation-rules).

---

## Responses

### Success Responses

- `200 OK` - Successful GET request
- `201 Created` - Resource created
- `204 No Content` - Resource deleted

### Error Responses

- `401 Unauthorized` - Not authenticated
- `403 Forbidden` - No permission
- `404 Not Found` - Resource not found
- `422 Unprocessable Entity` - Validation error

---

## Example Flows

### Create User Flow

1. Client sends POST `/users` with data
2. `StoreUserRequest` validates data
3. Controller creates `CreateUserPayload`
4. Controller executes `CreateUserCase`
5. Use case creates user
6. Controller returns `201 Created` with user data

### Update User Flow

1. Client sends PUT `/users/1` with data
2. `UpdateUserRequest` validates data
3. Controller creates `UpdateUserPayload`
4. Controller executes `UpdateUserCase`
5. Use case updates user
6. Controller returns `200 OK` with updated user

---

## Tests

- `UserControllerTest::test_can_list_users()`
- `UserControllerTest::test_can_create_user()`
- `UserControllerTest::test_cannot_create_duplicate_email()`
- `UserControllerTest::test_can_update_user()`
- `UserControllerTest::test_can_delete_user()`

---

**File**: `App\Http\Controllers\UserController`
**Created**: 
```

---

## PROJECT README TEMPLATE

```markdown
# Project Name

Brief project description and purpose.

---

## Tech Stack

- **Framework**: Laravel 11 / Symfony 7
- **PHP**: 8.3
- **Database**: MySQL 8.0
- **Cache**: Redis
- **Queue**: Redis

---

## Architecture

This project follows Clean Architecture principles:

```
src/
├── Domain/ (Business rules)
├── Application/ (Use cases)
└── Infrastructure/ (Framework, DB, External services)
```

See [Architecture Documentation](./docs/architecture.md) for details.

---

## Installation

### Requirements

- PHP 8.3+
- Composer 2.6+
- MySQL 8.0+ or PostgreSQL 15+
- Redis 7.0+

### Setup

```bash
# Clone repository
git clone [repo-url]
cd project-name

# Install dependencies
composer install

# Environment setup
cp .env.example .env
php artisan key:generate

# Database
php artisan migrate --seed

# Start server
php artisan serve
```

---

## Development

### Coding Standards

This project follows strict coding standards. See:

- [PHP Standards](../core/CORE-01-php-standards.md)
- [PHPDoc Standards](../core/CORE-03-phpdoc.md)
- [Testing Standards](../core/CORE-04-testing.md)

### Running Tests

```bash
# All tests
php artisan test

# With coverage
php artisan test --coverage

# Specific test
php artisan test --filter=UserTest
```

### Code Quality

```bash
# PHPStan
vendor/bin/phpstan analyse

# PHP CS Fixer
vendor/bin/php-cs-fixer fix

# All checks
composer check
```

---

## Documentation

<!-- Replace these paths with actual documentation links -->
- [API Documentation](./docs/api.md)
- [Architecture](./docs/architecture.md)
- [Database Schema](./docs/database.md)
- [Deployment](./docs/deployment.md)

---

## Contributing

<!-- Replace with actual standards documentation path -->
1. Read [Coding Standards](./docs/standards.md)
2. Create feature branch
3. Write tests
4. Submit pull request

---

## License

[License Type]

---

**Maintained By**: [Team Name]
```

---

## COPILOT INSTRUCTIONS

When creating documentation:

1. ✅ USE appropriate template
2. ✅ FILL all sections
3. ✅ INCLUDE code examples
4. ✅ ADD request/response samples
5. ✅ DOCUMENT business rules
6. ✅ LIST exceptions
7. ✅ SHOW test coverage
8. ✅ LINK related docs
9. ✅ KEEP updated
10. ✅ USE consistent formatting

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Architecture**: `../core/CORE-05-architecture.md`
- **DTOs**: `../spec/SPEC-02-dto-patterns.md`

---





