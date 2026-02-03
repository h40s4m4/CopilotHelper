# Symfony Framework Specifics

**Target Audience**: GitHub Copilot
**Prerequisites**: Read CORE-01, CORE-02, CORE-03 first

---

## CONTROLLER RULES

### Structure
```php
<?php

declare(strict_types=1);

namespace App\Controller;

// Project imports
use App\DTO\CreateUserPayload;
use App\UseCase\CreateUserCase;

// Symfony imports
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;

/**
 * Controller for user management.
 *
 * Routes:
 * - GET /users → index(): List users
 * - GET /users/{id} → show(): Show user details
 * - POST /users → create(): Create user
 * - PUT /users/{id} → update(): Update user
 * - DELETE /users/{id} → delete(): Delete user
 */
#[Route('/users')]
final class UserController extends AbstractController
{
    public function __construct(
        private readonly CreateUserCase $createUserCase
    ) {}
    
    #[Route('', name: 'user_list', methods: ['GET'])]
    public function index(): Response
    {
        return $this->render('user/index.html.twig', [
            'users' => $this->userService->findAll(),
        ]);
    }
    
    #[Route('/{id}', name: 'user_show', methods: ['GET'])]
    public function show(int $id): Response
    {
        $user = $this->userService->findOrFail($id);
        
        return $this->render('user/show.html.twig', [
            'user' => $user,
        ]);
    }
    
    #[Route('', name: 'user_create', methods: ['POST'])]
    public function create(Request $request): Response
    {
        $payload = CreateUserPayload::fromRequest($request);
        $user = $this->createUserCase->execute($payload);
        
        $this->addFlash('success', 'User created successfully');
        
        return $this->redirectToRoute('user_list');
    }
}
```

**Key Points**:
- Controllers are `final` but NOT `readonly`
- Use attributes (`#[Route]`) for routing
- Inject services via constructor
- Use `addFlash()` for flash messages
- Return `Response` objects

### Response Types
```php
// Render template
return $this->render('template.html.twig', ['data' => $data]);

// JSON response
return $this->json(['success' => true, 'data' => $data]);

// Redirect
return $this->redirectToRoute('route_name');
return $this->redirectToRoute('route_name', ['id' => $id]);

// Redirect to URL
return $this->redirect('/path/to/redirect');

// File download
return $this->file('/path/to/file.pdf');
```

### Flash Messages
```php
$this->addFlash('success', 'Operation completed successfully');
$this->addFlash('error', 'An error occurred');
$this->addFlash('warning', 'Warning message');
$this->addFlash('info', 'Informational message');
```

---

## FORMS

### Form Type
```php
<?php

declare(strict_types=1);

namespace App\Form;

use App\Entity\User;
use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\Extension\Core\Type\EmailType;
use Symfony\Component\Form\Extension\Core\Type\PasswordType;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\OptionsResolver\OptionsResolver;
use Symfony\Component\Validator\Constraints as Assert;

/**
 * Form type for user creation.
 */
final class CreateUserType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('name', TextType::class, [
                'label' => 'Full Name',
                'constraints' => [
                    new Assert\NotBlank(),
                    new Assert\Length(['min' => 2, 'max' => 255]),
                ],
            ])
            ->add('email', EmailType::class, [
                'label' => 'Email Address',
                'constraints' => [
                    new Assert\NotBlank(),
                    new Assert\Email(),
                ],
            ])
            ->add('password', PasswordType::class, [
                'label' => 'Password',
                'constraints' => [
                    new Assert\NotBlank(),
                    new Assert\Length(['min' => 8]),
                ],
            ]);
    }
    
    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefaults([
            'data_class' => User::class,
        ]);
    }
}
```

### Using Forms in Controllers
```php
#[Route('/users/new', name: 'user_new', methods: ['GET', 'POST'])]
public function new(Request $request): Response
{
    $user = new User();
    $form = $this->createForm(CreateUserType::class, $user);
    
    $form->handleRequest($request);
    
    if ($form->isSubmitted() && $form->isValid()) {
        $this->createUserCase->execute($user);
        
        $this->addFlash('success', 'User created successfully');
        
        return $this->redirectToRoute('user_list');
    }
    
    return $this->render('user/new.html.twig', [
        'form' => $form,
    ]);
}
```

---

## DOCTRINE ENTITIES

### Entity Structure
```php
<?php

declare(strict_types=1);

namespace App\Entity;

use App\Repository\UserRepository;
use Doctrine\DBAL\Types\Types;
use Doctrine\ORM\Mapping as ORM;

/**
 * User entity representing system users.
 */
#[ORM\Entity(repositoryClass: UserRepository::class)]
#[ORM\Table(name: 'users')]
final class User
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: Types::INTEGER)]
    private int|null $id = null;
    
    #[ORM\Column(type: Types::STRING, length: 255)]
    private string $name;
    
    #[ORM\Column(type: Types::STRING, length: 255, unique: true)]
    private string $email;
    
    #[ORM\Column(type: Types::STRING)]
    private string $password;
    
    #[ORM\ManyToOne(targetEntity: Role::class, inversedBy: 'users')]
    #[ORM\JoinColumn(nullable: false)]
    private Role $role;
    
    public function getId(): int|null
    {
        return $this->id;
    }
    
    public function getName(): string
    {
        return $this->name;
    }
    
    public function setName(string $name): self
    {
        $this->name = $name;
        return $this;
    }
    
    public function getEmail(): string
    {
        return $this->email;
    }
    
    public function setEmail(string $email): self
    {
        $this->email = $email;
        return $this;
    }
}
```

**Key Points**:
- Entities are `final` but NOT `readonly`
- Use attributes for ORM mapping
- Getters/setters for all properties
- Return `self` for fluent setters

---

## REPOSITORIES

### Repository Structure
```php
<?php

declare(strict_types=1);

namespace App\Repository;

use App\Entity\User;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

/**
 * Repository for User entity.
 *
 * @extends ServiceEntityRepository<User>
 */
final class UserRepository extends ServiceEntityRepository
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, User::class);
    }
    
    public function save(User $user): void
    {
        $this->getEntityManager()->persist($user);
        $this->getEntityManager()->flush();
    }
    
    public function remove(User $user): void
    {
        $this->getEntityManager()->remove($user);
        $this->getEntityManager()->flush();
    }
    
    public function findByEmail(string $email): User|null
    {
        return $this->findOneBy(['email' => $email]);
    }
    
    /**
     * @return array<int, User>
     */
    public function findActiveUsers(): array
    {
        return $this->createQueryBuilder('u')
            ->where('u.active = :active')
            ->setParameter('active', true)
            ->orderBy('u.name', 'ASC')
            ->getQuery()
            ->getResult();
    }
}
```

---

## SERVICES & DEPENDENCY INJECTION

### Service Configuration (YAML)
```yaml
# config/services.yaml
services:
    _defaults:
        autowire: true
        autoconfigure: true
        
    App\:
        resource: '../src/'
        exclude:
            - '../src/DependencyInjection/'
            - '../src/Entity/'
            - '../src/Kernel.php'
    
    # Explicit service configuration
    App\Service\EmailService:
        arguments:
            $mailerDsn: '%env(MAILER_DSN)%'
```

### Service Class
```php
<?php

declare(strict_types=1);

namespace App\Service;

use App\Entity\User;
use App\Repository\UserRepository;
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

/**
 * Service for user account operations.
 */
final readonly class UserService
{
    public function __construct(
        private UserRepository $repository,
        private UserPasswordHasherInterface $passwordHasher
    ) {}
    
    public function create(string $email, string $password, string $name): User
    {
        $user = new User();
        $user->setEmail($email);
        $user->setName($name);
        
        $hashedPassword = $this->passwordHasher->hashPassword($user, $password);
        $user->setPassword($hashedPassword);
        
        $this->repository->save($user);
        
        return $user;
    }
}
```

---

## TESTING WITH SYMFONY

### Functional Test (WebTestCase)
```php
<?php

declare(strict_types=1);

namespace Tests\Controller;

use App\Entity\User;
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

/**
 * Tests for UserController.
 */
final class UserControllerTest extends WebTestCase
{
    public function test_can_list_users(): void
    {
        // Arrange
        $client = static::createClient();
        
        // Act
        $crawler = $client->request('GET', '/users');
        
        // Assert
        $this->assertResponseIsSuccessful();
        $this->assertSelectorTextContains('h1', 'Users');
    }
    
    public function test_can_create_user_with_valid_data(): void
    {
        // Arrange
        $client = static::createClient();
        
        // Act
        $client->request('POST', '/users', [
            'name' => 'John Doe',
            'email' => 'john@example.com',
            'password' => 'password123',
        ]);
        
        // Assert
        $this->assertResponseRedirects('/users');
        
        $client->followRedirect();
        $this->assertSelectorExists('.alert-success');
    }
}
```

### Unit Test with Repository
```php
<?php

declare(strict_types=1);

namespace Tests\Repository;

use App\Entity\User;
use App\Repository\UserRepository;
use Symfony\Bundle\FrameworkBundle\Test\KernelTestCase;

/**
 * Tests for UserRepository.
 */
final class UserRepositoryTest extends KernelTestCase
{
    private UserRepository $repository;
    
    protected function setUp(): void
    {
        $kernel = self::bootKernel();
        $this->repository = $kernel->getContainer()
            ->get('doctrine')
            ->getRepository(User::class);
    }
    
    public function test_can_find_user_by_email(): void
    {
        // Arrange
        $user = new User();
        $user->setEmail('test@example.com');
        $user->setName('Test User');
        $this->repository->save($user);
        
        // Act
        $found = $this->repository->findByEmail('test@example.com');
        
        // Assert
        $this->assertInstanceOf(User::class, $found);
        $this->assertEquals('test@example.com', $found->getEmail());
    }
}
```

### Common Test Helpers
```php
// Create client
$client = static::createClient();

// Make request
$crawler = $client->request('GET', '/path');
$client->request('POST', '/path', ['field' => 'value']);

// Follow redirects
$client->followRedirect();

// Assert responses
$this->assertResponseIsSuccessful(); // 2xx
$this->assertResponseRedirects('/path');
$this->assertResponseStatusCodeSame(200);

// Assert selectors
$this->assertSelectorExists('.class');
$this->assertSelectorNotExists('.class');
$this->assertSelectorTextContains('h1', 'Title');

// Get container
$container = static::getContainer();
$service = $container->get(SomeService::class);
```

---

## FIXTURES

### Fixture Class
```php
<?php

declare(strict_types=1);

namespace App\DataFixtures;

use App\Entity\User;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;

/**
 * Fixtures for loading test users.
 */
final class UserFixtures extends Fixture
{
    public function __construct(
        private readonly UserPasswordHasherInterface $passwordHasher
    ) {}
    
    public function load(ObjectManager $manager): void
    {
        $admin = new User();
        $admin->setEmail('admin@example.com');
        $admin->setName('Admin User');
        $admin->setPassword(
            $this->passwordHasher->hashPassword($admin, 'admin123')
        );
        
        $manager->persist($admin);
        
        for ($i = 1; $i <= 10; $i++) {
            $user = new User();
            $user->setEmail("user{$i}@example.com");
            $user->setName("User {$i}");
            $user->setPassword(
                $this->passwordHasher->hashPassword($user, 'password')
            );
            
            $manager->persist($user);
        }
        
        $manager->flush();
    }
}
```

---

## CONSOLE COMMANDS

### Command Structure
```php
<?php

declare(strict_types=1);

namespace App\Command;

use Symfony\Component\Console\Attribute\AsCommand;
use Symfony\Component\Console\Command\Command;
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Input\InputOption;
use Symfony\Component\Console\Output\OutputInterface;
use Symfony\Component\Console\Style\SymfonyStyle;

/**
 * Command for cleaning up old logs.
 */
#[AsCommand(
    name: 'app:cleanup-logs',
    description: 'Remove logs older than specified days',
)]
final class CleanupLogsCommand extends Command
{
    protected function configure(): void
    {
        $this->addOption('days', null, InputOption::VALUE_REQUIRED, 'Days to keep', 30);
    }
    
    protected function execute(InputInterface $input, OutputInterface $output): int
    {
        $io = new SymfonyStyle($input, $output);
        $days = (int) $input->getOption('days');
        
        $io->info("Cleaning up logs older than {$days} days...");
        
        // Cleanup logic here
        
        $io->success('Cleanup completed!');
        
        return Command::SUCCESS;
    }
}
```

---

## USEFUL CONSOLE COMMANDS

```bash
# Controllers
php bin/console make:controller UserController

# Entities
php bin/console make:entity User

# Forms
php bin/console make:form CreateUserType

# Commands
php bin/console make:command app:cleanup-logs

# Tests
php bin/console make:test UserControllerTest
php bin/console make:test --unit UserServiceTest

# Run tests
php bin/phpunit
php bin/phpunit tests/Controller/UserControllerTest.php

# Database
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:schema:update --force

# Fixtures
php bin/console doctrine:fixtures:load

# Cache
php bin/console cache:clear
php bin/console cache:warmup

# Debug
php bin/console debug:router
php bin/console debug:container
php bin/console debug:autowiring
```

---

## EVENTS & LISTENERS

### Event Class
```php
<?php

declare(strict_types=1);

namespace App\Event;

use App\Entity\User;
use Symfony\Contracts\EventDispatcher\Event;

/**
 * Event dispatched when a user is created.
 */
final class UserCreatedEvent extends Event
{
    public function __construct(
        private readonly User $user
    ) {}
    
    public function getUser(): User
    {
        return $this->user;
    }
}
```

### Event Listener
```php
<?php

declare(strict_types=1);

namespace App\EventListener;

use App\Event\UserCreatedEvent;
use App\Service\EmailService;
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;

/**
 * Listener for user creation events.
 */
#[AsEventListener(event: UserCreatedEvent::class)]
final readonly class SendWelcomeEmailListener
{
    public function __construct(
        private EmailService $emailService
    ) {}
    
    public function __invoke(UserCreatedEvent $event): void
    {
        $this->emailService->sendWelcomeEmail($event->getUser());
    }
}
```

---

## REFERENCES

- **Core standards**: `../core/CORE-01-php-standards.md`
- **Exceptions**: `../core/CORE-02-exceptions.md`
- **PHPDoc**: `../core/CORE-03-phpdoc.md`
- **Testing**: `../core/CORE-04-testing.md`
- **Symfony Docs**: https://symfony.com/doc/current/index.html

---





