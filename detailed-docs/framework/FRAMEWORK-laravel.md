# Laravel Framework Specifics

**Target Audience**: GitHub Copilot
**Prerequisites**: Read CORE-01, CORE-02, CORE-03 first

---

## CONTROLLER RULES

### Structure
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

// Project imports
use App\Http\Requests\StoreUserRequest;
use App\UseCases\CreateUserCase;

// Laravel imports
use Illuminate\Http\RedirectResponse;
use Illuminate\View\View;

/**
 * Controller for user management.
 *
 * Routes:
 * - GET /users → index(): List users
 * - GET /users/create → create(): Show creation form
 * - POST /users → store(): Create user
 * - GET /users/{id} → show(): Show user details
 * - GET /users/{id}/edit → edit(): Show edit form
 * - PUT /users/{id} → update(): Update user
 * - DELETE /users/{id} → destroy(): Delete user
 */
final class UserController extends Controller
{
    public function __construct(
        private readonly CreateUserCase $createUserCase
    ) {}
    
    public function store(StoreUserRequest $request): RedirectResponse
    {
        $this->createUserCase->execute(
            CreateUserPayload::fromRequest($request)
        );
        
        return redirect()
            ->route('users.index')
            ->with('success', 'User created successfully');
    }
}
```

**Key Points**:
- Controllers are `final` but NOT `readonly` (mutable state)
- Inject UseCases, not Services
- No business logic in controllers
- Use Form Requests for validation
- Use named routes

### RESTful Method Names
| Method | Route | Purpose |
|--------|-------|---------|
| `index()` | GET /resource | List resources |
| `create()` | GET /resource/create | Show creation form |
| `store()` | POST /resource | Store new resource |
| `show()` | GET /resource/{id} | Show single resource |
| `edit()` | GET /resource/{id}/edit | Show edit form |
| `update()` | PUT /resource/{id} | Update resource |
| `destroy()` | DELETE /resource/{id} | Delete resource |

### Flash Messages
```php
// Success
return redirect()->route('users.index')
    ->with('success', 'User created successfully');

// Error
return redirect()->back()
    ->with('error', 'Failed to create user');

// Warning
return redirect()->back()
    ->with('warning', 'User exists but was not modified');

// Info
return redirect()->route('users.index')
    ->with('info', 'No changes were made');
```

---

## FORM REQUESTS

### Structure
```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

/**
 * Validation rules for user creation.
 *
 * Validates:
 * - Email format and uniqueness
 * - Password strength (min 8 chars)
 * - Required fields
 */
final class StoreUserRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true; // Or implement authorization logic
    }
    
    /**
     * @return array<string, array<int, string>>
     */
    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:255'],
            'email' => ['required', 'email', 'unique:users,email'],
            'password' => ['required', 'string', 'min:8', 'confirmed'],
            'role' => ['required', 'in:admin,user,moderator'],
        ];
    }
    
    /**
     * @return array<string, string>
     */
    public function messages(): array
    {
        return [
            'email.unique' => 'This email is already registered',
            'password.min' => 'Password must be at least 8 characters',
        ];
    }
}
```

---

## ELOQUENT MODELS

### Structure
```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;

/**
 * User model representing system users.
 *
 * @property int $id
 * @property string $name
 * @property string $email
 * @property string $password
 * @property int $role_id
 */
final class User extends Model
{
    use HasFactory;
    use SoftDeletes;
    
    protected $fillable = [
        'name',
        'email',
        'password',
        'role_id',
    ];
    
    protected $hidden = [
        'password',
        'remember_token',
    ];
    
    /**
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'email_verified_at' => 'datetime',
            'password' => 'hashed',
        ];
    }
    
    public function role(): BelongsTo
    {
        return $this->belongsTo(Role::class);
    }
    
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class);
    }
}
```

**Key Points**:
- Models are `final` but NOT `readonly`
- Use `$fillable` or `$guarded` (prefer `$fillable`)
- Hide sensitive fields with `$hidden`
- Define relationships with return type hints
- Use `casts()` method (Laravel 11+) or `$casts` property

---

## FACTORIES

### Structure
```php
<?php

declare(strict_types=1);

namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

/**
 * Factory for generating test users.
 *
 * @extends Factory<User>
 */
final class UserFactory extends Factory
{
    protected $model = User::class;
    
    /**
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }
    
    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
    
    public function admin(): static
    {
        return $this->state(fn (array $attributes) => [
            'role_id' => 1, // Admin role
        ]);
    }
}
```

---

## TESTING WITH LARAVEL

### Feature Test
```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Controllers;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

/**
 * Tests for UserController.
 *
 * Covers CRUD operations for users.
 */
final class UserControllerTest extends TestCase
{
    use RefreshDatabase;
    
    public function test_can_list_users_when_authenticated(): void
    {
        // Arrange
        $user = User::factory()->create();
        $otherUsers = User::factory()->count(5)->create();
        
        // Act
        $response = $this->actingAs($user)->get(route('users.index'));
        
        // Assert
        $response->assertOk();
        $response->assertViewHas('users');
    }
    
    public function test_can_create_user_with_valid_data(): void
    {
        // Arrange
        $admin = User::factory()->admin()->create();
        $userData = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123',
            'password_confirmation' => 'password123',
        ];
        
        // Act
        $response = $this->actingAs($admin)
            ->post(route('users.store'), $userData);
        
        // Assert
        $response->assertRedirect(route('users.index'));
        $response->assertSessionHas('success');
        $this->assertDatabaseHas('users', [
            'email' => 'john@example.com',
        ]);
    }
    
    public function test_cannot_create_user_with_duplicate_email(): void
    {
        // Arrange
        $existingUser = User::factory()->create(['email' => 'john@example.com']);
        $admin = User::factory()->admin()->create();
        $userData = [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123',
            'password_confirmation' => 'password123',
        ];
        
        // Act
        $response = $this->actingAs($admin)
            ->post(route('users.store'), $userData);
        
        // Assert
        $response->assertSessionHasErrors('email');
    }
}
```

### Common Test Helpers
```php
// Authentication
$this->actingAs($user)->get('/dashboard');

// Assert redirects
$response->assertRedirect(route('home'));

// Assert status codes
$response->assertOk(); // 200
$response->assertCreated(); // 201
$response->assertNoContent(); // 204
$response->assertNotFound(); // 404
$response->assertForbidden(); // 403
$response->assertUnauthorized(); // 401

// Assert view
$response->assertViewIs('users.index');
$response->assertViewHas('users');
$response->assertViewHas('users', function ($users) {
    return $users->count() === 5;
});

// Assert session
$response->assertSessionHas('success');
$response->assertSessionHasErrors('email');

// Assert database
$this->assertDatabaseHas('users', ['email' => 'test@example.com']);
$this->assertDatabaseMissing('users', ['email' => 'deleted@example.com']);
$this->assertDatabaseCount('users', 10);
$this->assertSoftDeleted('users', ['id' => 1]);

// Assert JSON (API)
$response->assertJson(['success' => true]);
$response->assertJsonStructure(['data' => ['id', 'name', 'email']]);
$response->assertJsonCount(10, 'data');
```

---

## JOBS & QUEUES

### Job Structure
```php
<?php

declare(strict_types=1);

namespace App\Jobs;

use App\Models\User;
use App\Services\EmailService;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;

/**
 * Job for sending welcome email to new users.
 */
final class SendWelcomeEmail implements ShouldQueue
{
    use Dispatchable;
    use InteractsWithQueue;
    use Queueable;
    use SerializesModels;
    
    public function __construct(
        private readonly User $user
    ) {}
    
    public function handle(EmailService $emailService): void
    {
        $emailService->sendWelcomeEmail($this->user);
    }
}
```

**Note**: Jobs are NOT `readonly` (use SerializesModels trait)

---

## COMMANDS (Artisan)

### Command Structure
```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;

/**
 * Command for cleaning up old logs.
 */
final class CleanupLogsCommand extends Command
{
    protected $signature = 'logs:cleanup {--days=30 : Days to keep}';
    protected $description = 'Remove logs older than specified days';
    
    public function handle(): int
    {
        $days = (int) $this->option('days');
        
        $this->info("Cleaning up logs older than {$days} days...");
        
        // Cleanup logic here
        
        $this->info('Cleanup completed!');
        
        return self::SUCCESS;
    }
}
```

---

## USEFUL ARTISAN COMMANDS

```bash
# Controllers
php artisan make:controller UserController
php artisan make:controller UserController --resource
php artisan make:controller Api/UserController --api
php artisan make:controller ExportUsersController --invokable

# Models
php artisan make:model User -mfsc
# -m: migration, -f: factory, -s: seeder, -c: controller

# Requests
php artisan make:request StoreUserRequest

# Tests
php artisan make:test UserControllerTest
php artisan make:test UserServiceTest --unit

# Jobs
php artisan make:job SendWelcomeEmail

# Run tests
php artisan test
php artisan test --filter UserControllerTest
php artisan test --coverage

# Routes
php artisan route:list
php artisan route:list --name=users

# Cache
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
php artisan optimize:clear
```

---

## MIDDLEWARE

### Custom Middleware
```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Middleware for checking user role.
 */
final class CheckRole
{
    public function handle(Request $request, Closure $next, string $role): Response
    {
        if (!$request->user()?->hasRole($role)) {
            abort(403, 'Unauthorized action');
        }
        
        return $next($request);
    }
}
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Exceptions**: `../core/CORE-02-exceptions.md`
- **PHPDoc**: `../core/CORE-03-phpdoc.md`
- **Testing**: `../core/CORE-04-testing.md`
- **Laravel Docs**: https://laravel.com/docs

---





