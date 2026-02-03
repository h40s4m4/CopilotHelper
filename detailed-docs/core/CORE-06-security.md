# Security Best Practices

**Target**: GitHub Copilot
**Priority**: MANDATORY - Apply ALL rules

---

## MANDATORY RULES (ALWAYS IMPLEMENT)

### Rule 1: Input Validation
**Apply to**: ALL user inputs

```php
// ✅ ALWAYS validate before use
final readonly class CreateUserCase
{
    public function execute(CreateUserPayload $payload): UserResponse
    {
        // Type validation (done by payload)
        // Business validation
        if (!$this->emailValidator->isValid($payload->email)) {
            throw new InvalidEmailException($payload->email);
        }
        
        if (strlen($payload->password) < 8) {
            throw new WeakPasswordException();
        }
        
        // Sanitize if needed
        $name = $this->sanitizer->sanitize($payload->name);
        
        // Proceed
    }
}
```

**Rules**:
- ✅ Validate ALL inputs (type + business rules)
- ✅ Use strict types (`declare(strict_types=1)`)
- ✅ Sanitize user-generated content
- ✅ Whitelist, never blacklist
- ❌ NEVER trust any input

---

### Rule 2: SQL Injection Prevention
**Apply to**: ALL database queries

```php
// ✅ ALWAYS use prepared statements (ORM handles this)
final class UserRepository
{
    public function findByEmail(string $email): User|null
    {
        // ORM with parameters (SAFE)
        return $this->em
            ->createQuery('SELECT u FROM User u WHERE u.email = :email')
            ->setParameter('email', $email)
            ->getOneOrNullResult();
    }
    
    // Query builder (SAFE)
    public function findActive(): array
    {
        return $this->createQueryBuilder('u')
            ->where('u.active = :active')
            ->setParameter('active', true)
            ->getQuery()
            ->getResult();
    }
}

// ❌ NEVER concatenate queries
public function findByEmailUnsafe(string $email): User|null
{
    $sql = "SELECT * FROM users WHERE email = '" . $email . "'"; // DANGEROUS
    return $this->em->getConnection()->executeQuery($sql);
}
```

**Rules**:
- ✅ ALWAYS use ORM/Query Builder
- ✅ ALWAYS use parameter binding
- ❌ NEVER concatenate SQL strings
- ❌ NEVER use raw input in queries

---

### Rule 3: XSS Prevention
**Apply to**: ALL output to HTML

```php
// ✅ Template engines escape by default
// Twig (Laravel Blade, Symfony Twig)
{{ user.name }}  <!-- Auto-escaped -->

// ✅ Manual escaping when needed
$safeName = htmlspecialchars($user->getName(), ENT_QUOTES, 'UTF-8');

// ✅ For JSON (framework handles)
return response()->json(['name' => $user->getName()]); // Safe

// ❌ NEVER output raw user input
echo $request->get('name'); // DANGEROUS
```

**Rules**:
- ✅ Use template engines (auto-escape)
- ✅ Escape manually if not using templates
- ✅ Validate and sanitize inputs
- ❌ NEVER trust user content in HTML
- ❌ NEVER use `{!! $var !!}` or `{{ var|raw }}` with user input

---

### Rule 4: CSRF Protection
**Apply to**: ALL state-changing operations

```php
// ✅ Framework CSRF (enabled by default)
// Laravel: automatic in forms
<form method="POST" action="/users">
    @csrf  <!-- Auto-generates token -->
    <!-- form fields -->
</form>

// Symfony: automatic in forms
$form = $this->createForm(UserType::class);

// ✅ API with token
final class UserController
{
    #[Route('/api/users', methods: ['POST'])]
    public function store(Request $request): Response
    {
        // Verify CSRF token for stateful APIs
        if (!$this->isCsrfTokenValid('create_user', $request->get('_token'))) {
            throw new InvalidCsrfTokenException();
        }
    }
}

// ✅ For stateless APIs: Use JWT/OAuth (no CSRF needed)
```

**Rules**:
- ✅ Enable framework CSRF protection
- ✅ Include CSRF tokens in forms
- ✅ Verify tokens on state-changing operations
- ✅ Use SameSite cookies
- ❌ NEVER disable CSRF without alternative

---

### Rule 5: Password Hashing
**Apply to**: ALL password storage

```php
// ✅ ALWAYS use strong hashing
final readonly class PasswordHasher
{
    // Use framework hasher
    public function hash(string $plainPassword): string
    {
        // Laravel
        return Hash::make($plainPassword);
        
        // Symfony
        return $this->passwordHasher->hashPassword($user, $plainPassword);
        
        // Native PHP (fallback)
        return password_hash($plainPassword, PASSWORD_ARGON2ID);
    }
    
    public function verify(string $plainPassword, string $hash): bool
    {
        // Laravel
        return Hash::check($plainPassword, $hash);
        
        // Symfony
        return $this->passwordHasher->isPasswordValid($user, $plainPassword);
        
        // Native PHP
        return password_verify($plainPassword, $hash);
    }
}

// ❌ NEVER use weak hashing
public function hashWeak(string $password): string
{
    return md5($password); // DANGEROUS
    return sha1($password); // DANGEROUS
    return hash('sha256', $password); // DANGEROUS (no salt)
}
```

**Rules**:
- ✅ Use Argon2id or bcrypt
- ✅ Framework password hashers (preferred)
- ✅ Minimum 8 characters
- ✅ Require complexity (uppercase, lowercase, numbers, symbols)
- ❌ NEVER store plain passwords
- ❌ NEVER use MD5, SHA1, or unsalted hashes

---

### Rule 6: API Authentication
**Apply to**: ALL API endpoints

#### JWT Pattern
```php
// ✅ JWT with proper claims
final readonly class JWTAuthenticator
{
    public function generateToken(User $user): string
    {
        return JWT::encode([
            'sub' => $user->getId(),
            'email' => $user->getEmail(),
            'iat' => time(),
            'exp' => time() + 3600, // 1 hour
            'nbf' => time(),
        ], $this->secret, 'HS256');
    }
    
    public function validateToken(string $token): array
    {
        try {
            $decoded = JWT::decode($token, new Key($this->secret, 'HS256'));
            
            // Check expiration
            if ($decoded->exp < time()) {
                throw new TokenExpiredException();
            }
            
            return (array) $decoded;
        } catch (Exception $e) {
            throw new InvalidTokenException();
        }
    }
}

// ✅ Use in middleware
final class AuthenticateJWT
{
    public function handle(Request $request, Closure $next): Response
    {
        $token = $request->bearerToken();
        
        if (!$token) {
            throw new MissingTokenException();
        }
        
        $claims = $this->authenticator->validateToken($token);
        
        // Attach user to request
        $request->merge(['auth_user_id' => $claims['sub']]);
        
        return $next($request);
    }
}
```

#### OAuth 2.0 Pattern
```php
// ✅ Use established libraries
// Laravel Passport, Symfony OAuth2 Bundle
// Never implement OAuth from scratch
```

**Rules**:
- ✅ Use JWT or OAuth 2.0
- ✅ Include expiration (`exp`)
- ✅ Validate tokens on every request
- ✅ Use HTTPS only
- ✅ Rotate secrets regularly
- ❌ NEVER send tokens in URL
- ❌ NEVER store tokens in localStorage (XSS risk)

---

### Rule 7: Rate Limiting
**Apply to**: ALL public endpoints

```php
// ✅ Framework rate limiting
// Laravel
Route::middleware(['throttle:60,1'])->group(function () {
    Route::post('/api/users', [UserController::class, 'store']);
});

// Symfony
#[Route('/api/users', methods: ['POST'])]
#[RateLimit(limit: 60, period: 60)]
public function store(Request $request): Response

// ✅ Custom rate limiter
final class RateLimiter
{
    public function check(string $key, int $maxAttempts, int $decaySeconds): bool
    {
        $attempts = $this->cache->get($key, 0);
        
        if ($attempts >= $maxAttempts) {
            throw new TooManyRequestsException();
        }
        
        $this->cache->put($key, $attempts + 1, $decaySeconds);
        
        return true;
    }
}

// ✅ Apply to sensitive operations
final class LoginController
{
    public function login(LoginRequest $request): Response
    {
        $key = 'login:' . $request->ip();
        
        $this->rateLimiter->check($key, maxAttempts: 5, decaySeconds: 300);
        
        // Proceed with login
    }
}
```

**Rules**:
- ✅ Limit login attempts (5 per 5 min)
- ✅ Limit API calls (60 per minute)
- ✅ Limit password reset (3 per hour)
- ✅ Use IP + user combination
- ✅ Return 429 status code

---

### Rule 8: Sensitive Data Handling
**Apply to**: ALL sensitive information

```php
// ✅ Encrypt sensitive data at rest
final readonly class EncryptionService
{
    public function encrypt(string $data): string
    {
        // Laravel
        return Crypt::encryptString($data);
        
        // Native PHP
        return openssl_encrypt(
            $data,
            'AES-256-GCM',
            $this->key,
            OPENSSL_RAW_DATA,
            $iv,
            $tag
        );
    }
    
    public function decrypt(string $encrypted): string
    {
        // Laravel
        return Crypt::decryptString($encrypted);
    }
}

// ✅ Never log sensitive data
final readonly class Logger
{
    public function logUserAction(User $user, string $action): void
    {
        $this->logger->info($action, [
            'user_id' => $user->getId(),
            // ❌ DON'T: 'password' => $user->getPassword()
            // ❌ DON'T: 'credit_card' => $card->getNumber()
        ]);
    }
}

// ✅ Mask sensitive data in responses
final readonly class UserResponse
{
    public function __construct(
        public int $id,
        public string $name,
        public string $email,
        public string $phone
    ) {}
    
    public function toArray(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'phone' => $this->maskPhone($this->phone), // Masked
        ];
    }
    
    private function maskPhone(string $phone): string
    {
        return 'XXX-XXX-' . substr($phone, -4);
    }
}
```

**Rules**:
- ✅ Encrypt PII at rest
- ✅ Use HTTPS for transmission
- ✅ Mask data in logs and responses
- ✅ Secure delete (overwrite, not just unlink)
- ❌ NEVER log passwords, tokens, credit cards
- ❌ NEVER expose sensitive data in errors

---

## SECURITY HEADERS (ALWAYS)

```php
// ✅ Set security headers
final class SecurityHeadersMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);
        
        $response->headers->set('X-Frame-Options', 'DENY');
        $response->headers->set('X-Content-Type-Options', 'nosniff');
        $response->headers->set('X-XSS-Protection', '1; mode=block');
        $response->headers->set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
        $response->headers->set('Content-Security-Policy', "default-src 'self'");
        $response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
        
        return $response;
    }
}
```

---

## FILE UPLOAD SECURITY

```php
// ✅ Validate file uploads
final readonly class FileUploadValidator
{
    private const ALLOWED_TYPES = ['image/jpeg', 'image/png', 'image/gif'];
    private const MAX_SIZE = 5 * 1024 * 1024; // 5MB
    
    public function validate(UploadedFile $file): void
    {
        // Check size
        if ($file->getSize() > self::MAX_SIZE) {
            throw new FileTooLargeException();
        }
        
        // Check type
        if (!in_array($file->getMimeType(), self::ALLOWED_TYPES)) {
            throw new InvalidFileTypeException();
        }
        
        // Check extension
        $extension = $file->getClientOriginalExtension();
        if (!in_array($extension, ['jpg', 'jpeg', 'png', 'gif'])) {
            throw new InvalidFileExtensionException();
        }
        
        // Verify content matches extension
        $finfo = finfo_open(FILEINFO_MIME_TYPE);
        $mimeType = finfo_file($finfo, $file->getPathname());
        finfo_close($finfo);
        
        if (!in_array($mimeType, self::ALLOWED_TYPES)) {
            throw new InvalidFileContentException();
        }
    }
    
    public function generateSafeName(UploadedFile $file): string
    {
        // Generate random name (don't trust user filename)
        return bin2hex(random_bytes(16)) . '.' . $file->getClientOriginalExtension();
    }
}
```

---

## SESSION SECURITY

```php
// ✅ Secure session configuration
// config/session.php
return [
    'secure' => true, // HTTPS only
    'httponly' => true, // Not accessible via JavaScript
    'samesite' => 'strict', // CSRF protection
    'lifetime' => 120, // 2 hours
    'expire_on_close' => false,
];

// ✅ Regenerate session ID on privilege change
final class LoginController
{
    public function login(LoginRequest $request): Response
    {
        // Authenticate user
        $user = $this->authenticator->authenticate(
            $request->email,
            $request->password
        );
        
        // Regenerate session ID
        $request->session()->regenerate();
        
        // Store user
        $request->session()->put('user_id', $user->getId());
        
        return redirect('/dashboard');
    }
}
```

---

## COPILOT CHECKLIST

When writing code:

1. ✅ Validate ALL user inputs (type + business)
2. ✅ Use ORM/Query Builder (never concatenate SQL)
3. ✅ Escape output (use template engines)
4. ✅ Enable CSRF protection
5. ✅ Hash passwords (Argon2id/bcrypt)
6. ✅ Implement authentication (JWT/OAuth)
7. ✅ Apply rate limiting
8. ✅ Encrypt sensitive data
9. ✅ Set security headers
10. ✅ Validate file uploads
11. ✅ Secure sessions
12. ✅ NEVER trust user input
13. ✅ NEVER log sensitive data
14. ✅ ALWAYS use HTTPS

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Error handling**: `../spec/SPEC-01-error-handling.md`

---





