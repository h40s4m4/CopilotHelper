# Common Code Patterns - Quick Reference

**Purpose**: Ready-to-use code patterns for common scenarios

---

## 🎯 CRUD Operations

### Create
```php
final readonly class CreateUserCase
{
    public function __construct(
        private UserService $service,
        private EventDispatcher $events
    ) {}
    
    public function execute(CreateUserPayload $payload): UserResponse
    {
        // Validate
        if ($this->service->emailExists($payload->email)) {
            throw new EmailAlreadyExistsException($payload->email);
        }
        
        // Create
        $user = $this->service->create([
            'name' => $payload->name,
            'email' => $payload->email,
        ]);
        
        // Event
        $this->events->dispatch(new UserCreatedEvent($user->getId()));
        
        return UserResponse::fromEntity($user);
    }
}
```

### Update
```php
final readonly class UpdateUserCase
{
    public function execute(int $id, UpdateUserPayload $payload): UserResponse
    {
        $user = $this->service->findOrFail($id);
        
        // Check permissions
        if (!$this->canUpdate($user)) {
            throw new UnauthorizedException();
        }
        
        // Update
        $this->service->update($user, [
            'name' => $payload->name,
        ]);
        
        return UserResponse::fromEntity($user);
    }
}
```

### Delete
```php
final readonly class DeleteUserCase
{
    public function execute(int $id): void
    {
        $user = $this->service->findOrFail($id);
        
        // Check can delete
        if ($user->hasActiveSubscription()) {
            throw new CannotDeleteUserException();
        }
        
        $this->service->delete($user);
    }
}
```

---

## 🔐 Authentication Patterns

### Login
```php
final readonly class LoginCase
{
    public function execute(LoginPayload $payload): AuthResponse
    {
        // Rate limiting
        $this->rateLimiter->check('login:' . $payload->email, 5, 300);
        
        // Find user
        $user = $this->service->findByEmail($payload->email);
        if (!$user) {
            throw new InvalidCredentialsException();
        }
        
        // Verify password
        if (!password_verify($payload->password, $user->getPassword())) {
            throw new InvalidCredentialsException();
        }
        
        // Generate token
        $token = $this->tokenGenerator->generate($user);
        
        return new AuthResponse($token, UserResponse::fromEntity($user));
    }
}
```

### Register
```php
final readonly class RegisterCase
{
    public function execute(RegisterPayload $payload): AuthResponse
    {
        // Check exists
        if ($this->service->emailExists($payload->email)) {
            throw new EmailAlreadyExistsException();
        }
        
        // Hash password
        $hashedPassword = password_hash($payload->password, PASSWORD_ARGON2ID);
        
        // Create user
        $user = $this->service->create([
            'name' => $payload->name,
            'email' => $payload->email,
            'password' => $hashedPassword,
        ]);
        
        // Generate token
        $token = $this->tokenGenerator->generate($user);
        
        // Send welcome email
        $this->events->dispatch(new UserRegisteredEvent($user->getId()));
        
        return new AuthResponse($token, UserResponse::fromEntity($user));
    }
}
```

---

## 📋 Validation Patterns

### Email Validation
```php
final readonly class EmailValidator
{
    public function validate(string $email): void
    {
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidEmailException($email);
        }
        
        // Check domain
        $domain = explode('@', $email)[1] ?? '';
        if (!checkdnsrr($domain, 'MX')) {
            throw new InvalidEmailDomainException($domain);
        }
    }
}
```

### Password Validation
```php
final readonly class PasswordValidator
{
    public function validate(string $password): void
    {
        if (strlen($password) < 8) {
            throw new PasswordTooShortException();
        }
        
        if (!preg_match('/[A-Z]/', $password)) {
            throw new PasswordNeedsUppercaseException();
        }
        
        if (!preg_match('/[a-z]/', $password)) {
            throw new PasswordNeedsLowercaseException();
        }
        
        if (!preg_match('/[0-9]/', $password)) {
            throw new PasswordNeedsNumberException();
        }
    }
}
```

---

## 🔄 Transaction Patterns

### Single Transaction
```php
final readonly class TransferMoneyCase
{
    public function execute(TransferPayload $payload): TransferResponse
    {
        return $this->db->transaction(function () use ($payload) {
            // Deduct from sender
            $this->accountService->deduct(
                $payload->fromAccountId,
                $payload->amount
            );
            
            // Add to receiver
            $this->accountService->add(
                $payload->toAccountId,
                $payload->amount
            );
            
            // Create record
            $transfer = $this->transferService->create([
                'from' => $payload->fromAccountId,
                'to' => $payload->toAccountId,
                'amount' => $payload->amount,
            ]);
            
            return TransferResponse::fromEntity($transfer);
        });
    }
}
```

---

## 📊 Pagination Pattern

### List with Pagination
```php
final readonly class ListUsersCase
{
    public function execute(ListUsersPayload $payload): UserCollectionResponse
    {
        $query = $this->service->query();
        
        // Apply filters
        if ($payload->search) {
            $query->whereLike('name', $payload->search);
        }
        
        if ($payload->role) {
            $query->whereRole($payload->role);
        }
        
        // Paginate
        $users = $query->paginate(
            page: $payload->page,
            perPage: $payload->perPage
        );
        
        return UserCollectionResponse::fromEntities(
            $users->items(),
            $users->total(),
            $users->currentPage(),
            $users->perPage()
        );
    }
}
```

---

## 🔍 Search Pattern

### Full-Text Search
```php
final readonly class SearchUsersCase
{
    public function execute(SearchPayload $payload): UserCollectionResponse
    {
        // Validate
        if (strlen($payload->query) < 3) {
            throw new SearchQueryTooShortException();
        }
        
        // Search
        $users = $this->service->search(
            query: $payload->query,
            limit: $payload->limit ?? 20
        );
        
        return UserCollectionResponse::fromEntities(
            $users,
            count($users),
            1,
            $payload->limit ?? 20
        );
    }
}
```

---

## 📁 File Upload Pattern

### Upload and Validate
```php
final readonly class UploadAvatarCase
{
    public function execute(int $userId, UploadedFile $file): AvatarResponse
    {
        // Validate file
        $this->fileValidator->validate($file, [
            'mimeTypes' => ['image/jpeg', 'image/png'],
            'maxSize' => 5 * 1024 * 1024, // 5MB
        ]);
        
        // Get user
        $user = $this->userService->findOrFail($userId);
        
        // Delete old avatar
        if ($user->getAvatar()) {
            $this->storage->delete($user->getAvatar());
        }
        
        // Store new avatar
        $path = $this->storage->store($file, 'avatars');
        
        // Update user
        $this->userService->update($user, ['avatar' => $path]);
        
        return new AvatarResponse($path);
    }
}
```

---

## 🔔 Notification Pattern

### Send Notification
```php
final readonly class SendNotificationCase
{
    public function execute(SendNotificationPayload $payload): void
    {
        // Get recipients
        $users = $this->userService->findByIds($payload->userIds);
        
        // Create notification
        $notification = $this->notificationService->create([
            'title' => $payload->title,
            'message' => $payload->message,
            'type' => $payload->type,
        ]);
        
        // Send to each user
        foreach ($users as $user) {
            $this->notificationService->sendToUser($notification, $user);
        }
        
        // Dispatch event
        $this->events->dispatch(
            new NotificationSentEvent($notification->getId(), $payload->userIds)
        );
    }
}
```

---

## 🎫 Token Generation Pattern

### JWT Token
```php
final readonly class TokenGenerator
{
    public function generate(User $user): string
    {
        return JWT::encode([
            'sub' => $user->getId(),
            'email' => $user->getEmail(),
            'role' => $user->getRole()->getName(),
            'iat' => time(),
            'exp' => time() + 3600, // 1 hour
        ], $this->secret, 'HS256');
    }
    
    public function validate(string $token): array
    {
        try {
            $decoded = JWT::decode($token, new Key($this->secret, 'HS256'));
            
            if ($decoded->exp < time()) {
                throw new TokenExpiredException();
            }
            
            return (array) $decoded;
        } catch (Exception $e) {
            throw new InvalidTokenException();
        }
    }
}
```

---

## 🔄 Retry Pattern

### Retry with Exponential Backoff
```php
final readonly class RetryableOperation
{
    public function execute(callable $operation, int $maxAttempts = 3): mixed
    {
        $attempt = 0;
        
        while (true) {
            try {
                return $operation();
            } catch (TemporaryException $e) {
                $attempt++;
                
                if ($attempt >= $maxAttempts) {
                    throw $e;
                }
                
                // Exponential backoff
                $delay = 100 * (2 ** ($attempt - 1)); // 100ms, 200ms, 400ms
                usleep($delay * 1000);
                
                $this->logger->info("Retrying operation, attempt {$attempt}");
            }
        }
    }
}
```

---

## 📧 Email Pattern

### Send Email
```php
final readonly class SendEmailCase
{
    public function execute(SendEmailPayload $payload): void
    {
        // Validate
        $this->emailValidator->validate($payload->to);
        
        // Create email
        $email = new Email(
            to: $payload->to,
            subject: $payload->subject,
            body: $payload->body
        );
        
        // Send
        try {
            $this->mailer->send($email);
        } catch (MailerException $e) {
            $this->logger->error('Failed to send email', [
                'to' => $payload->to,
                'error' => $e->getMessage(),
            ]);
            
            throw new EmailSendFailedException($e);
        }
        
        // Log success
        $this->logger->info('Email sent', ['to' => $payload->to]);
    }
}
```

---

**Use these patterns as starting points and adapt to your needs!**
