# PHP Testing Standards

**Target Audience**: GitHub Copilot
**Priority**: Apply when writing tests

---

## MANDATORY RULES

### Rule 1: File Structure
```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Services;

use PHPUnit\Framework\TestCase;

/**
 * Tests for UserService class.
 *
 * Covers user creation, retrieval, update, and deletion.
 */
final class UserServiceTest extends TestCase
{
    // Tests here
}
```

**Requirements**:
- `declare(strict_types=1);` always first
- `final class` for all test classes
- Full type declarations
- PHPDoc describing what's being tested

### Rule 2: Test Method Naming
```php
// ✅ DESCRIPTIVE names (preferred)
public function test_creates_user_with_valid_data(): void
public function test_throws_exception_when_email_exists(): void
public function test_returns_null_when_user_not_found(): void

// ✅ ALTERNATIVE: @test annotation
/**
 * @test
 */
public function creates_user_with_valid_data(): void

// ❌ BAD: Non-descriptive
public function testCreate(): void
public function test1(): void
```

---

## AAA PATTERN (Mandatory)

Every test MUST follow Arrange-Act-Assert:

```php
public function test_calculates_order_total_with_tax(): void
{
    // Arrange: Setup test data and dependencies
    $calculator = new OrderCalculator(taxRate: 0.21);
    $order = new Order(subtotal: 100.00);
    
    // Act: Execute the operation being tested
    $total = $calculator->calculate($order);
    
    // Assert: Verify the result
    $this->assertEquals(121.00, $total);
}
```

**Always use comments** to mark the three sections.

---

## TEST TYPES

### Unit Tests
**Location**: `tests/Unit/`
**Purpose**: Test isolated logic without dependencies

```php
final class EmailValidatorTest extends TestCase
{
    public function test_validates_correct_email_format(): void
    {
        // Arrange
        $validator = new EmailValidator();
        
        // Act
        $result = $validator->isValid('user@example.com');
        
        // Assert
        $this->assertTrue($result);
    }
    
    public function test_rejects_invalid_email_format(): void
    {
        // Arrange
        $validator = new EmailValidator();
        
        // Act
        $result = $validator->isValid('invalid-email');
        
        // Assert
        $this->assertFalse($result);
    }
}
```

### Integration Tests
**Location**: `tests/Integration/`
**Purpose**: Test interaction between components

```php
final class UserServiceIntegrationTest extends TestCase
{
    public function test_creates_user_with_repository(): void
    {
        // Arrange
        $repository = new UserRepository($this->getConnection());
        $service = new UserService($repository);
        $data = ['name' => 'John', 'email' => 'john@test.com'];
        
        // Act
        $user = $service->create($data);
        
        // Assert
        $this->assertInstanceOf(User::class, $user);
        $this->assertEquals('John', $user->getName());
    }
}
```

---

## TESTING EXCEPTIONS

```php
public function test_throws_exception_when_user_not_found(): void
{
    // Arrange
    $repository = $this->createMock(UserRepository::class);
    $repository->method('find')->willReturn(null);
    $service = new UserService($repository);
    
    // Assert (expectation before act)
    $this->expectException(UserNotFoundException::class);
    $this->expectExceptionMessage('User with ID 999 not found');
    
    // Act
    $service->findOrFail(999);
}
```

**Note**: Exception expectations come BEFORE the action.

---

## MOCKING DEPENDENCIES

### Simple Mock
```php
public function test_sends_welcome_email_on_registration(): void
{
    // Arrange
    $mailer = $this->createMock(MailerInterface::class);
    $mailer->expects($this->once())
           ->method('send')
           ->with($this->callback(function ($email) {
               return $email->getTo() === 'user@test.com'
                   && $email->getSubject() === 'Welcome';
           }));
    
    $service = new UserService($mailer);
    
    // Act
    $service->register('user@test.com', 'password123');
    
    // Assert: Mock verifies the call
}
```

### Mock with Return Value
```php
public function test_calculates_discount_based_on_user_level(): void
{
    // Arrange
    $user = $this->createMock(User::class);
    $user->method('getLevel')->willReturn('premium');
    
    $calculator = new DiscountCalculator();
    
    // Act
    $discount = $calculator->calculate($user, 100);
    
    // Assert
    $this->assertEquals(20, $discount); // 20% for premium
}
```

---

## DATA PROVIDERS

For testing multiple scenarios:

```php
/**
 * @dataProvider invalidEmailProvider
 */
public function test_rejects_invalid_emails(string $email): void
{
    // Arrange
    $validator = new EmailValidator();
    
    // Act
    $result = $validator->isValid($email);
    
    // Assert
    $this->assertFalse($result);
}

/**
 * @return array<int, array{0: string}>
 */
public static function invalidEmailProvider(): array
{
    return [
        ['invalid'],
        ['missing@domain'],
        ['@nodomain.com'],
        ['spaces in@email.com'],
    ];
}
```

---

## ASSERTION GUIDELINES

### Common Assertions
```php
// Equality
$this->assertEquals($expected, $actual);
$this->assertSame($expected, $actual); // Strict comparison

// Boolean
$this->assertTrue($value);
$this->assertFalse($value);

// Null
$this->assertNull($value);
$this->assertNotNull($value);

// Types
$this->assertInstanceOf(User::class, $object);
$this->assertIsArray($value);
$this->assertIsString($value);

// Arrays
$this->assertCount(5, $array);
$this->assertArrayHasKey('name', $array);
$this->assertContains('value', $array);

// Strings
$this->assertStringContainsString('needle', $haystack);
$this->assertStringStartsWith('prefix', $string);
```

### Custom Messages
```php
$this->assertEquals(
    expected: 100,
    actual: $result,
    message: 'Order total should equal subtotal + tax'
);
```

---

## TEST ORGANIZATION

### Group Related Tests
```php
final class UserServiceTest extends TestCase
{
    // Registration tests
    public function test_registers_user_with_valid_data(): void {}
    public function test_fails_registration_with_existing_email(): void {}
    public function test_fails_registration_with_weak_password(): void {}
    
    // Authentication tests
    public function test_authenticates_user_with_correct_credentials(): void {}
    public function test_fails_authentication_with_wrong_password(): void {}
    public function test_locks_account_after_failed_attempts(): void {}
}
```

### Use Setup/Teardown When Needed
```php
final class DatabaseTest extends TestCase
{
    private Connection $connection;
    
    protected function setUp(): void
    {
        $this->connection = $this->createConnection();
        $this->connection->beginTransaction();
    }
    
    protected function tearDown(): void
    {
        $this->connection->rollBack();
    }
    
    public function test_saves_user_to_database(): void
    {
        // Test uses $this->connection
    }
}
```

---

## TESTING STRATEGIES

### Test One Thing Per Test
```php
// ✅ GOOD: Focused test
public function test_calculates_subtotal_correctly(): void
{
    $calculator = new OrderCalculator();
    $result = $calculator->calculateSubtotal(10, 5.00);
    $this->assertEquals(50.00, $result);
}

// ❌ BAD: Testing multiple things
public function test_order_calculation(): void
{
    $calculator = new OrderCalculator();
    
    // Testing subtotal
    $subtotal = $calculator->calculateSubtotal(10, 5.00);
    $this->assertEquals(50.00, $subtotal);
    
    // Testing tax (should be separate test)
    $tax = $calculator->calculateTax($subtotal);
    $this->assertEquals(10.50, $tax);
    
    // Testing total (should be separate test)
    $total = $calculator->calculateTotal($subtotal, $tax);
    $this->assertEquals(60.50, $total);
}
```

### Test Edge Cases
```php
public function test_handles_empty_input(): void { }
public function test_handles_null_input(): void { }
public function test_handles_maximum_value(): void { }
public function test_handles_negative_value(): void { }
public function test_handles_zero_value(): void { }
```

### Test Happy Path and Error Path
```php
// Happy path
public function test_creates_order_successfully(): void { }

// Error paths
public function test_fails_when_stock_unavailable(): void { }
public function test_fails_when_payment_declined(): void { }
public function test_fails_when_user_unauthorized(): void { }
```

---

## NAMING CONVENTIONS

### Test Class Naming
```php
// Class being tested: UserService
// Test class: UserServiceTest

// Class being tested: EmailValidator
// Test class: EmailValidatorTest
```

### Test Method Naming Patterns
```php
// Pattern: test_{what}_{when}_{expected}
test_creates_user_when_data_valid_then_returns_user()
test_throws_exception_when_email_exists()
test_returns_null_when_user_not_found()

// Pattern: test_{behavior}_with_{condition}
test_calculates_discount_with_premium_membership()
test_validates_email_with_special_characters()

// Pattern: test_{should}_{what}_{when}
test_should_send_email_when_user_registers()
test_should_log_error_when_payment_fails()
```

---

## COPILOT CHECKLIST

When writing tests:

1. ✅ START with `declare(strict_types=1);`
2. ✅ USE `final class` for test classes
3. ✅ WRITE descriptive test names
4. ✅ FOLLOW AAA pattern (Arrange-Act-Assert)
5. ✅ ADD comments for each AAA section
6. ✅ TEST one thing per test method
7. ✅ MOCK external dependencies
8. ✅ TEST both happy and error paths
9. ✅ TEST edge cases
10. ✅ USE data providers for multiple scenarios
11. ✅ ASSERT with descriptive messages
12. ✅ DOCUMENT what's being tested in PHPDoc

---

## AVOID THESE MISTAKES

### ❌ Testing Implementation Details
```php
// BAD: Testing internal method
public function test_internal_calculation(): void
{
    $service = new UserService();
    $result = $service->internalCalculate(); // Private method
    $this->assertEquals(100, $result);
}

// GOOD: Testing public behavior
public function test_calculates_user_score(): void
{
    $service = new UserService();
    $result = $service->calculateScore($user);
    $this->assertEquals(100, $result);
}
```

### ❌ Tests Depending on Each Other
```php
// BAD: Dependent tests
private static $user;

public function test_1_creates_user(): void
{
    self::$user = $service->create($data);
}

public function test_2_updates_user(): void
{
    $service->update(self::$user); // Depends on test_1
}

// GOOD: Independent tests
public function test_creates_user(): void
{
    $user = $service->create($data);
    // ...
}

public function test_updates_user(): void
{
    $user = $service->create($data); // Create own data
    $service->update($user);
    // ...
}
```

### ❌ Overly Complex Setup
```php
// BAD: Too much setup
public function test_something(): void
{
    // 50 lines of setup...
    
    // Act
    $result = $service->doSomething();
    
    // Assert
    $this->assertTrue($result);
}

// GOOD: Extract to helper methods
public function test_something(): void
{
    // Arrange
    $scenario = $this->createCompleteScenario();
    
    // Act
    $result = $service->doSomething();
    
    // Assert
    $this->assertTrue($result);
}

private function createCompleteScenario(): Scenario
{
    // Complex setup here
}
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **PHPDoc**: `../core/CORE-03-phpdoc.md`
- **Framework-specific testing**: `../framework/FRAMEWORK-laravel.md`, `../framework/FRAMEWORK-symfony.md`

---





