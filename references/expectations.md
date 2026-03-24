# PestPHP 4 Expectations Reference

Concise reference for Pest 4 expectations, modifiers, higher-order expectations, custom expectations, and the architectural expectations that are easy to misuse during upgrades.

## Table of Contents

1. Value expectations
2. Type expectations
3. String expectations
4. Array and iterable expectations
5. Object expectations
6. Architecture-only expectations
7. Exception expectations
8. File system expectations
9. Snapshot expectations
10. Negation and modifiers
11. Higher-order expectations
12. Custom expectations
13. Scoped expectations
14. Sequences and `each`

## 1. Value expectations

```php
expect($value)->toBe(3);
expect($value)->toEqual(3);
expect($value)->toBeTrue();
expect($value)->toBeTruthy();
expect($value)->toBeFalse();
expect($value)->toBeFalsy();
expect($value)->toBeNull();
expect($value)->toBeEmpty();
expect($value)->toBeGreaterThan(5);
expect($value)->toBeGreaterThanOrEqual(5);
expect($value)->toBeLessThan(10);
expect($value)->toBeLessThanOrEqual(10);
expect($value)->toBeBetween(1, 10);
expect($value)->toEqualWithDelta(10, 0.5);
expect($value)->toBeIn(['draft', 'published']);
expect($value)->toBeOne();
expect($value)->toBeZero();
expect($value)->toBeInfinite();
expect($value)->toBeNan();
```

## 2. Type expectations

```php
expect($value)->toBeString();
expect($value)->toBeInt();
expect($value)->toBeInteger();
expect($value)->toBeFloat();
expect($value)->toBeNumeric();
expect($value)->toBeDigits();
expect($value)->toBeBool();
expect($value)->toBeCallable();
expect($value)->toBeArray();
expect($value)->toBeObject();
expect($value)->toBeResource();
expect($value)->toBeScalar();
expect($value)->toBeIterable();
expect($value)->toBeInstanceOf(Foo::class);
```

## 3. String expectations

```php
expect($str)->toContain('needle');
expect($str)->toContain('Pest', 'PHP');
expect($str)->toStartWith('He');
expect($str)->toEndWith('llo');
expect($str)->toMatch('/^[a-z]+$/');
expect($str)->toHaveLength(5);
expect($str)->toBeJson();
expect($str)->toBeUuid();
expect($str)->toBeUrl();
expect($str)->toBeSlug();
expect($str)->toBeUppercase();
expect($str)->toBeLowercase();
expect($str)->toBeAlpha();
expect($str)->toBeAlphaNumeric();
expect($str)->toBeSnakeCase();
expect($str)->toBeKebabCase();
expect($str)->toBeCamelCase();
expect($str)->toBeStudlyCase();
```

## 4. Array and iterable expectations

```php
expect($arr)->toHaveCount(3);
expect($arr)->toHaveLength(3);
expect($arr)->toContain('item');
expect($arr)->toContainEqual('1');
expect($arr)->toContainOnlyInstancesOf(User::class);
expect($arr)->toHaveKey('name');
expect($arr)->toHaveKey('name', 'Alice');
expect($arr)->toHaveKey('user.name');
expect($arr)->toHaveKeys(['id', 'name']);
expect($arr)->toMatchArray(['id' => 1]);
expect($arr)->toEqualCanonicalizing([3, 1, 2]);
expect($arr)->toHaveSameSize(['a', 'b', 'c']);
expect($arr)->toHaveSnakeCaseKeys();
expect($arr)->toHaveKebabCaseKeys();
expect($arr)->toHaveCamelCaseKeys();
expect($arr)->toHaveStudlyCaseKeys();
```

## 5. Object expectations

```php
expect($obj)->toHaveProperty('name');
expect($obj)->toHaveProperty('name', 'Alice');
expect($obj)->toHaveProperties(['name', 'email']);
expect($obj)->toHaveProperties([
    'name' => 'Alice',
    'email' => 'alice@example.com',
]);
expect($obj)->toMatchObject([
    'name' => 'Alice',
]);
```

## 6. Architecture-only expectations

Some expectations that look like regular expectations are architectural expectations in modern Pest and should receive a class string or namespace target, not a live object.

```php
expect(App\Service\Mailer::class)->toHaveMethod('send');
expect(App\Service\Mailer::class)->toHaveMethods(['send', 'queue']);
expect(App\Http\Controller\UserController::class)->toExtend(BaseController::class);
expect(App\Contracts\Notifier::class)->toImplement(SomeInterface::class);
expect(App\Support\SomeClass::class)->toUse(SomeTrait::class);
expect('App')->not->toHaveSuspiciousCharacters();
```

Use these inside `arch()` tests when enforcing structure and conventions.

## 7. Exception expectations

```php
expect(fn () => divide(1, 0))->toThrow(DivisionByZeroError::class);
expect(fn () => divide(1, 0))->toThrow(DivisionByZeroError::class, 'Division by zero');
expect(fn () => riskyCall())->toThrow(RuntimeException::class);
expect(fn () => riskyCall())->toThrow(new RuntimeException('Boom'));

it('throws on invalid input', function () {
    validateAge(-1);
})->throws(InvalidArgumentException::class, 'Age must be positive');
```

## 8. File system expectations

```php
expect('/path/to/file')->toBeFile();
expect('/path/to/dir')->toBeDirectory();
expect('/path/to/file')->toBeReadableFile();
expect('/path/to/file')->toBeWritableFile();
expect('/path/to/dir')->toBeReadableDirectory();
expect('/path/to/dir')->toBeWritableDirectory();
```

## 9. Snapshot expectations

```php
expect($value)->toMatchSnapshot();
expect($html)->toMatchSnapshot();
```

Snapshots are stored in `tests/.pest/snapshots`. Update with `--update-snapshots`.

## 10. Negation and modifiers

Negate any expectation with `->not->`:

```php
expect($value)->not->toBeEmpty();
expect($arr)->not->toContain('missing');
expect($str)->not->toStartWith('X');
```

Chain across values with `and()`:

```php
expect($name)->toBe('Alice')
    ->and($email)->toEndWith('@example.com')
    ->and($age)->toBeGreaterThan(18);
```

Conditionally apply expectations with `when()` and `unless()`:

```php
expect($value)
    ->when($isProduction, fn ($e) => $e->not->toBeNull())
    ->toBeString();

expect($value)
    ->unless($isOptional, fn ($e) => $e->not->toBeEmpty())
    ->toBeString();
```

Debug modifiers:

```php
expect($value)->dd();
expect($value)->ddWhen($shouldStop);
expect($value)->ddUnless($shouldContinue);
expect($value)->dump();
expect($value)->ray();
```

Structure modifiers:

```php
expect('{"name":"Nuno"}')
    ->json()
    ->name->toBe('Nuno');

expect($status)->match($country, [
    'US' => 'English',
    'EE' => 'Estonian',
]);
```

## 11. Higher-order expectations

Access properties and method calls directly from the expectation chain:

```php
expect($user)
    ->name->toBe('Alice')
    ->email->toContain('@')
    ->getFullName()->toBe('Alice Smith');
```

Works with arrays too:

```php
expect(['name' => 'Alice', 'projects' => ['Pest', 'PHP']])
    ->name->toBe('Alice')
    ->projects->toHaveCount(2)
    ->each->toBeString();

expect(['Dan', 'Luke', 'Nuno'])
    ->{0}->toBe('Dan')
    ->{2}->toBe('Nuno');
```

## 12. Custom expectations

Define custom expectations in `tests/Pest.php`.

```php
expect()->extend('toBeWithinRange', function (int $min, int $max) {
    return $this
        ->toBeGreaterThanOrEqual($min)
        ->toBeLessThanOrEqual($max);
});

expect()->extend('toBeEven', function () {
    expect($this->value % 2)->toBe(0, "{$this->value} is not even");
});
```

Use them like any built-in expectation:

```php
expect(5)->toBeWithinRange(1, 10);
expect(8)->toBeEven();
```

You can also intercept or pipe built-in expectations for advanced behavior, but keep that rare and local to codebases that genuinely need it.

## 13. Scoped expectations

Use `scoped()` to lock into nested structures cleanly.

```php
expect($user)
    ->name->toBe('Alice')
    ->address()->scoped(fn ($address) => $address
        ->line1->toBe('123 Main St')
        ->city->toBe('Springfield')
        ->country->toBe('US')
    );
```

## 14. Sequences and `each`

Validate ordered sequences:

```php
expect($users)->sequence(
    fn ($user) => $user->name->toBe('Alice'),
    fn ($user) => $user->name->toBe('Bob'),
    fn ($user) => $user->name->toBe('Charlie'),
);

expect(['foo', 'bar', 'baz'])->sequence('foo', 'bar', 'baz');
```

Apply assertions to each item in an iterable:

```php
expect([1, 2, 3])->each->toBeInt();
expect([1, 2, 3])->each->toBeGreaterThan(0);

expect($users)->each(fn ($user) =>
    $user->name->toBeString()
        ->email->toContain('@')
);
```

## Practical guidance

- Prefer `toBe()` when type identity matters and `toEqual()` when value coercion is acceptable.
- Prefer `toMatchArray()` or `toMatchObject()` for subset assertions instead of asserting massive payloads verbatim.
- Use architectural expectations only with namespaces or class strings.
- Reach for custom expectations only after a pattern repeats several times.
- Do not turn expectations into unreadable chains; split the test when the intent becomes dense.