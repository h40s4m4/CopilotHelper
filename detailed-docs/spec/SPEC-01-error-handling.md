# Error Handling Standards

**Target**: GitHub Copilot
**Priority**: MANDATORY - Implement ALL patterns

---

## EXCEPTION HIERARCHY (ALWAYS)

### Structure
```
Exception (PHP base)
├── LogicException
│   ├── InvalidArgumentException
│   ├── DomainException
│   └── LengthException
│
└── RuntimeException
    ├── OutOfBoundsException
    ├── UnexpectedValueException
    └── PDOException
```

### Custom Hierarchy (MANDATORY)
```
AppException (base for all custom)
├── ValidationException
│   ├── InvalidEmailException
│   ├── WeakPasswordException
│   └── InvalidInputException
│
├── ResourceException
│   ├── ResourceNotFoundException
│   ├── ResourceAlreadyExistsException
│   └── ResourceConflictException
│
├── AuthenticationException
│   ├── InvalidCredentialsException
│   ├── TokenExpiredException
│   └── UnauthorizedException
│
└── InfrastructureException
    ├── DatabaseException
    ├── ExternalServiceException
    └── FileSystemException
```

---

## CUSTOM EXCEPTIONS (ALWAYS CREATE)

### Base Exception
```php
<?php

declare(strict_types=1);

namespace App\Exception;

use Exception;

/**
 * Base exception for all application exceptions.
 */
abstract class AppException extends Exception
{
    public function __construct(
        string $message = '',
        int $code = 0,
        Exception|null $previous = null
    ) {
        parent::__construct($message, $code, $previous);
    }
    
    /**
     * Get HTTP status code for this exception.
     */
    abstract public function getHttpStatusCode(): int;
    
    /**
     * Get error code for API responses.
     */
    abstract public function getErrorCode(): string;
    
    /**
     * Check if exception should be logged.
     */
    public function shouldLog(): bool
    {
        return true;
    }
    
    /**
     * Check if exception should be reported to monitoring.
     */
    public function shouldReport(): bool
    {
        return true;
    }
}
```

### Validation Exceptions
```php
<?php

declare(strict_types=1);

namespace App\Exception;

/**
 * Base for validation exceptions.
 */
abstract class ValidationException extends AppException
{
    public function getHttpStatusCode(): int
    {
        return 422; // Unprocessable Entity
    }
    
    public function shouldReport(): bool
    {
        return false; // Don't report validation errors
    }
}

/**
 * Thrown when email format is invalid.
 */
final class InvalidEmailException extends ValidationException
{
    public function __construct(string $email)
    {
        parent::__construct("Invalid email format: {$email}");
    }
    
    public function getErrorCode(): string
    {
        return 'INVALID_EMAIL';
    }
}

/**
 * Thrown when password is too weak.
 */
final class WeakPasswordException extends ValidationException
{
    public function __construct(string $reason = 'Password does not meet requirements')
    {
        parent::__construct($reason);
    }
    
    public function getErrorCode(): string
    {
        return 'WEAK_PASSWORD';
    }
}
```

### Resource Exceptions
```php
<?php

declare(strict_types=1);

namespace App\Exception;

/**
 * Base for resource exceptions.
 */
abstract class ResourceException extends AppException
{
    public function shouldReport(): bool
    {
        return false; // Expected exceptions
    }
}

/**
 * Thrown when resource is not found.
 */
final class ResourceNotFoundException extends ResourceException
{
    public function __construct(string $resource, int|string $id)
    {
        parent::__construct("Resource '{$resource}' with ID '{$id}' not found");
    }
    
    public function getHttpStatusCode(): int
    {
        return 404;
    }
    
    public function getErrorCode(): string
    {
        return 'RESOURCE_NOT_FOUND';
    }
}

/**
 * Thrown when resource already exists.
 */
final class ResourceAlreadyExistsException extends ResourceException
{
    public function __construct(string $resource, string $identifier)
    {
        parent::__construct("Resource '{$resource}' with '{$identifier}' already exists");
    }
    
    public function getHttpStatusCode(): int
    {
        return 409; // Conflict
    }
    
    public function getErrorCode(): string
    {
        return 'RESOURCE_ALREADY_EXISTS';
    }
}
```

### Infrastructure Exceptions
```php
<?php

declare(strict_types=1);

namespace App\Exception;

/**
 * Base for infrastructure exceptions.
 */
abstract class InfrastructureException extends AppException
{
    public function shouldReport(): bool
    {
        return true; // Always report infrastructure issues
    }
}

/**
 * Thrown when database operation fails.
 */
final class DatabaseException extends InfrastructureException
{
    public function getHttpStatusCode(): int
    {
        return 500;
    }
    
    public function getErrorCode(): string
    {
        return 'DATABASE_ERROR';
    }
}

/**
 * Thrown when external service fails.
 */
final class ExternalServiceException extends InfrastructureException
{
    public function __construct(
        string $service,
        string $message,
        Exception|null $previous = null
    ) {
        parent::__construct("External service '{$service}' failed: {$message}", 0, $previous);
    }
    
    public function getHttpStatusCode(): int
    {
        return 503; // Service Unavailable
    }
    
    public function getErrorCode(): string
    {
        return 'EXTERNAL_SERVICE_ERROR';
    }
}
```

---

## ERROR LOGGING (ALWAYS)

### Log Levels
```php
// ✅ Use appropriate log levels
final readonly class Logger
{
    public function logException(Exception $exception): void
    {
        if ($exception instanceof ValidationException) {
            $this->logger->warning($exception->getMessage(), [
                'exception' => $exception,
            ]);
        } elseif ($exception instanceof ResourceException) {
            $this->logger->notice($exception->getMessage(), [
                'exception' => $exception,
            ]);
        } elseif ($exception instanceof InfrastructureException) {
            $this->logger->error($exception->getMessage(), [
                'exception' => $exception,
                'trace' => $exception->getTraceAsString(),
            ]);
        } else {
            $this->logger->critical($exception->getMessage(), [
                'exception' => $exception,
                'trace' => $exception->getTraceAsString(),
            ]);
        }
    }
}
```

**Log Levels**:
- `DEBUG`: Detailed debug information
- `INFO`: Interesting events (user login, SQL logs)
- `NOTICE`: Normal but significant events
- `WARNING`: Exceptional occurrences that are not errors
- `ERROR`: Runtime errors that don't require immediate action
- `CRITICAL`: Critical conditions (system component unavailable)
- `ALERT`: Action must be taken immediately
- `EMERGENCY`: System is unusable

---

## USER-FACING MESSAGES (DEV vs PROD)

```php
// ✅ Different messages for dev and prod
final readonly class ExceptionHandler
{
    public function render(Exception $exception): array
    {
        if ($exception instanceof AppException) {
            return [
                'error' => [
                    'code' => $exception->getErrorCode(),
                    'message' => $this->getUserMessage($exception),
                    'details' => $this->getDetails($exception),
                ],
            ];
        }
        
        // Generic error for unknown exceptions
        return [
            'error' => [
                'code' => 'INTERNAL_ERROR',
                'message' => 'An unexpected error occurred',
                'details' => $this->getDetails($exception),
            ],
        ];
    }
    
    private function getUserMessage(AppException $exception): string
    {
        // Return safe message
        return $exception->getMessage();
    }
    
    private function getDetails(Exception $exception): array|null
    {
        // Only in development
        if (!$this->isProduction()) {
            return [
                'file' => $exception->getFile(),
                'line' => $exception->getLine(),
                'trace' => $exception->getTraceAsString(),
            ];
        }
        
        return null;
    }
}
```

**Rules**:
- ✅ Production: Generic, safe messages
- ✅ Development: Detailed error information
- ✅ Never expose: Stack traces, file paths, SQL queries (in prod)
- ✅ Always: User-friendly error codes

---

## ERROR MONITORING (ALWAYS INTEGRATE)

```php
// ✅ Integrate with monitoring service
final readonly class ErrorMonitor
{
    public function report(Exception $exception): void
    {
        // Sentry, Bugsnag, Rollbar, etc.
        if ($exception instanceof AppException && !$exception->shouldReport()) {
            return; // Don't report expected exceptions
        }
        
        $this->sentry->captureException($exception, [
            'user' => $this->getCurrentUser(),
            'extra' => $this->getContext(),
        ]);
    }
    
    private function getCurrentUser(): array|null
    {
        // Get authenticated user info
        return $this->auth->user() ? [
            'id' => $this->auth->user()->getId(),
            'email' => $this->auth->user()->getEmail(),
        ] : null;
    }
    
    private function getContext(): array
    {
        return [
            'environment' => $this->config->get('app.env'),
            'request_id' => $this->request->id(),
            'url' => $this->request->url(),
            'method' => $this->request->method(),
        ];
    }
}
```

---

## RETRY STRATEGIES (IMPLEMENT FOR EXTERNAL SERVICES)

```php
// ✅ Retry with exponential backoff
final readonly class RetryHandler
{
    public function __construct(
        private int $maxAttempts = 3,
        private int $initialDelayMs = 100
    ) {}
    
    public function execute(callable $operation): mixed
    {
        $attempt = 0;
        
        while (true) {
            try {
                return $operation();
            } catch (ExternalServiceException $e) {
                $attempt++;
                
                if ($attempt >= $this->maxAttempts) {
                    throw $e;
                }
                
                // Exponential backoff
                $delay = $this->initialDelayMs * (2 ** ($attempt - 1));
                usleep($delay * 1000);
                
                $this->logger->info("Retrying operation, attempt {$attempt}/{$this->maxAttempts}");
            }
        }
    }
}

// Usage
$result = $this->retryHandler->execute(function () {
    return $this->externalApi->fetchData();
});
```

---

## CIRCUIT BREAKER PATTERN (IMPLEMENT FOR CRITICAL SERVICES)

```php
// ✅ Circuit breaker for failing services
final class CircuitBreaker
{
    private const STATE_CLOSED = 'closed'; // Normal operation
    private const STATE_OPEN = 'open'; // Reject requests
    private const STATE_HALF_OPEN = 'half_open'; // Testing recovery
    
    public function __construct(
        private string $serviceName,
        private int $failureThreshold = 5,
        private int $timeoutSeconds = 60
    ) {}
    
    public function execute(callable $operation): mixed
    {
        $state = $this->getState();
        
        if ($state === self::STATE_OPEN) {
            if ($this->shouldAttemptReset()) {
                $this->setState(self::STATE_HALF_OPEN);
            } else {
                throw new ServiceUnavailableException($this->serviceName);
            }
        }
        
        try {
            $result = $operation();
            $this->onSuccess();
            return $result;
        } catch (Exception $e) {
            $this->onFailure();
            throw $e;
        }
    }
    
    private function onSuccess(): void
    {
        if ($this->getState() === self::STATE_HALF_OPEN) {
            $this->setState(self::STATE_CLOSED);
            $this->resetFailureCount();
        }
    }
    
    private function onFailure(): void
    {
        $this->incrementFailureCount();
        
        if ($this->getFailureCount() >= $this->failureThreshold) {
            $this->setState(self::STATE_OPEN);
            $this->setOpenedAt(time());
        }
    }
    
    private function shouldAttemptReset(): bool
    {
        $openedAt = $this->getOpenedAt();
        return (time() - $openedAt) >= $this->timeoutSeconds;
    }
}
```

---

## API ERROR RESPONSES (ALWAYS)

### Standard Format
```php
// ✅ Consistent error response format
final readonly class ErrorResponse
{
    public function __construct(
        private string $code,
        private string $message,
        private array|null $details = null,
        private int $statusCode = 500
    ) {}
    
    public function toArray(): array
    {
        $response = [
            'success' => false,
            'error' => [
                'code' => $this->code,
                'message' => $this->message,
            ],
        ];
        
        if ($this->details !== null) {
            $response['error']['details'] = $this->details;
        }
        
        return $response;
    }
    
    public function toJsonResponse(): JsonResponse
    {
        return new JsonResponse(
            $this->toArray(),
            $this->statusCode
        );
    }
}

// Usage in exception handler
public function render(Exception $exception): JsonResponse
{
    if ($exception instanceof ValidationException) {
        return new ErrorResponse(
            code: $exception->getErrorCode(),
            message: $exception->getMessage(),
            details: $this->getValidationErrors($exception),
            statusCode: 422
        )->toJsonResponse();
    }
    
    // ... other exception types
}
```

### Validation Errors Format
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The given data was invalid",
    "details": {
      "email": ["The email field is required", "The email must be valid"],
      "password": ["The password must be at least 8 characters"]
    }
  }
}
```

---

## COPILOT CHECKLIST

When handling errors:

1. ✅ CREATE specific exception classes
2. ✅ EXTEND from AppException base
3. ✅ IMPLEMENT getHttpStatusCode() and getErrorCode()
4. ✅ LOG with appropriate level
5. ✅ RETURN safe messages in production
6. ✅ INTEGRATE with error monitoring
7. ✅ USE retry strategy for external services
8. ✅ IMPLEMENT circuit breaker for critical services
9. ✅ RETURN consistent error format in APIs
10. ✅ NEVER expose sensitive data in errors

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Security**: `../core/CORE-06-security.md`

---





