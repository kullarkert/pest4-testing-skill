---
name: pest4-testing-skill
description: "Framework-agnostic PestPHP 4 testing skill. Use when writing, running, debugging, upgrading, or refactoring PHP tests with Pest 4. Covers TDD, expectations, datasets, hooks, Mockery, architecture testing, mutation testing, browser testing, smoke testing, visual regression, accessibility testing, stress testing, test sharding, type coverage, profanity checking, snapshot testing, skipLocally, skipOnCi, and Pest 4 upgrade concerns in any PHP project. Triggers on any mention of "pest", "pestphp", "pest test", "write tests", "unit test", "feature test", "TDD", "test-driven", "expectations", "arch test", "mutation testing", "datasets" in a PHP context. Works with any PHP project — no Laravel, Symfony, or other framework dependency required."
---

# PestPHP 4 Testing (Framework-Agnostic)

Write and run Pest 4 tests for any PHP project. Keep the guidance framework-agnostic by default, but use framework helpers when the host project already provides them.

## When to use

- Writing new unit, integration, feature, browser, or stress tests for PHP code.
- Adopting TDD (RED → GREEN → REFACTOR) in a PHP project.
- Upgrading an existing Pest 2 or Pest 3 suite to Pest 4.
- Debugging failing Pest tests, flaky tests, or slow test suites.
- Adding architecture rules to enforce codebase conventions.
- Adding mutation testing to measure whether tests actually detect regressions.
- Adding browser smoke, accessibility, visual regression, or end-to-end checks.
- Adding stress tests for endpoints or services.
- Adding profanity checking to enforce professional code standards.
- Adding snapshot testing for output stability checks.
- Configuring CI with test sharding and browser test infrastructure.
- Migrating PHPUnit-style assertions to Pest expectations.

## Pest 4 baseline

- Pest 4 requires PHP 8.3 or newer.
- Pest 4 is built on PHPUnit 12, so PHPUnit 12 config and behavioral changes may affect the suite.
- Upgrade `pestphp/pest` and Pest-maintained plugins to `^4.0`.
- The archived `pestphp/pest-plugin-watch` and `pestphp/pest-plugin-faker` plugins are no longer part of the active Pest 4 ecosystem.
- If snapshot names change during upgrade, run `./vendor/bin/pest --update-snapshots`.

## Core workflow: RED -> GREEN -> REFACTOR

Every feature, bugfix, or refactor starts with a failing test.

1. **RED**: Write one failing test that describes the expected behavior. Run it and confirm it fails for the correct reason.
2. **GREEN**: Write the minimum production code required to make that test pass.
3. **REFACTOR**: Improve test and production code while keeping the suite green.

Repeat per behavior. Do not add production behavior without first locking in an expectation.

## Project structure

```text
your-project/
├── tests/
│   ├── Unit/
│   ├── Feature/
│   ├── Browser/           # Optional, for browser tests
│   ├── Arch/              # Optional, for architecture tests
│   ├── Datasets/          # Optional, shared datasets
│   ├── Pest.php
│   └── TestCase.php       # Optional, framework-specific base case
├── phpunit.xml
└── composer.json
```

Use directories intentionally:

- `Unit/`: isolated logic, no filesystem, network, browser, or database unless explicitly unavoidable.
- `Feature/`: broader integration paths, HTTP, database, queues, events, or service wiring.
- `Browser/`: real-browser user flows, smoke testing, accessibility checks, console error checks, visual regression.
- `Arch/`: structural rules and codebase constraints.

## Writing tests

Use `test()` or `it()`. Prefer short, behavior-focused descriptions.

```php
test('sum adds two numbers', function () {
    expect(sum(1, 2))->toBe(3);
});

it('returns zero for empty input', function () {
    expect(sum())->toBe(0);
});
```

Group related behaviors with `describe()` when it improves readability.

```php
describe('Calculator', function () {
    describe('add', function () {
        it('sums positive numbers', function () {
            expect((new Calculator)->add(2, 3))->toBe(5);
        });

        it('handles negatives', function () {
            expect((new Calculator)->add(-1, -2))->toBe(-3);
        });
    });
});
```

## Expectations API

Prefer `expect()` over raw PHPUnit assertions unless a PHPUnit-only assertion is materially clearer.

```php
expect($value)->toBe(3);
expect($value)->toEqual(3);
expect($value)->toBeTrue();
expect($value)->toBeFalse();
expect($value)->toBeNull();
expect($value)->toBeEmpty();
expect($value)->toBeString();
expect($value)->toBeInt();
expect($value)->toBeArray();
expect($value)->toBeInstanceOf(Foo::class);
expect($value)->toContain('needle');
expect($value)->toHaveKey('name');
expect($value)->toHaveKeys(['id', 'name']);
expect($value)->toHaveCount(3);
expect($value)->toHaveLength(10);
expect($value)->toMatch('/regex/');
expect($value)->toStartWith('He');
expect($value)->toEndWith('lo');
expect($value)->toBeBetween(1, 10);
expect($value)->toBeGreaterThan(5);
expect($value)->toBeLessThan(10);
expect($value)->toHaveProperty('name');
expect($value)->toHaveProperties(['name', 'email']);
expect($value)->toBeSlug();
expect($value)->toBeIn(['draft', 'published']);
expect($value)->toBeJson();
expect($value)->toBeUrl();
expect($value)->toBeUuid();
expect($value)->toMatchArray(['id' => 1, 'name' => 'Alice']);
expect($value)->toMatchObject(['name' => 'Alice']);
expect($value)->toMatchSnapshot();
expect($value)->toEqualCanonicalizing([3, 1, 2]);
expect(fn () => riskyCall())->toThrow(InvalidArgumentException::class);
expect(fn () => riskyCall())->toThrow(InvalidArgumentException::class, 'msg');
```

Negate with `->not->`:

```php
expect($value)->not->toBeEmpty();
```

Chain across values with `and()` or higher-order expectations:

```php
expect($user)
    ->name->toBe('Alice')
    ->email->toEndWith('@example.com')
    ->isActive()->toBeTrue()
    ->and($user->roles)->toContain('admin');
```

Read `references/expectations.md` for file system expectations, conditional modifiers (`when`/`unless`), JSON chaining, sequences, scoped expectations, custom expectations, and the full assertion catalogue.

## Datasets

Use datasets instead of copy-pasting structurally identical tests.

```php
it('validates emails', function (string $email, bool $valid) {
    expect(isValidEmail($email))->toBe($valid);
})->with([
    'valid email' => ['user@example.com', true],
    'missing @' => ['userexample.com', false],
    'empty string' => ['', false],
]);
```

Shared datasets belong in `tests/Datasets/` or `tests/Pest.php`.

```php
dataset('valid-emails', [
    'simple' => ['user@example.com'],
    'subdomain' => ['user@mail.example.com'],
]);

it('accepts valid emails', function (string $email) {
    expect(isValidEmail($email))->toBeTrue();
})->with('valid-emails');
```

Combine datasets with `->with(...)->with(...)` for cartesian product:

```php
it('renders page in locale', function (string $route, string $locale) {
    // tests every route × locale combination
})->with(['/home', '/about'])->with(['en', 'fr', 'de']);
```

## Hooks

```php
beforeEach(function () {
    $this->calculator = new Calculator();
});

afterEach(function () {
    // cleanup
});

beforeAll(function () {
    // runs once before the file; $this is not available
});

afterAll(function () {
    // runs once after the file; $this is not available
});
```

Hooks declared inside `describe()` only apply to that scope.

## Pest.php configuration

```php
// tests/Pest.php
pest()->extend(TestCase::class)->in('Feature');

pest()->beforeEach(function () {
    // global setup
});

expect()->extend('toBeValidEmail', function () {
    return $this->toMatch('/^[^@]+@[^@]+\.[^@]+$/');
});
```

Add browser defaults in Pest 4 when the project uses browser testing:

```php
pest()->browser()->timeout(10000);
pest()->browser()->inFirefox();
```

## Mocking with Mockery

Require Mockery when needed:

```bash
composer require mockery/mockery --dev
```

```php
use Mockery;

it('sends notification', function () {
    $mailer = Mockery::mock(MailerInterface::class);

    $mailer->shouldReceive('send')
        ->once()
        ->with('user@example.com', Mockery::type('string'))
        ->andReturn(true);

    $service = new NotificationService($mailer);

    expect($service->notify('user@example.com', 'Hello'))->toBeTrue();
});

afterEach(function () {
    Mockery::close();
});
```

## Architecture testing

Use architecture tests to enforce conventions without executing business logic.

```php
arch('source code does not use dd or dump')
    ->expect('App')
    ->not->toUse(['dd', 'dump', 'var_dump', 'die']);

arch('controllers are suffixed correctly')
    ->expect('App\\Controller')
    ->toHaveSuffix('Controller');

arch('value objects are final and readonly')
    ->expect('App\\ValueObject')
    ->toBeFinal()
    ->toBeReadonly();

arch('source code does not contain suspicious characters')
    ->expect('App')
    ->not->toHaveSuspiciousCharacters();
// Requires the intl PHP extension. Enabled by default in the php preset.
```

Presets remain a fast baseline:

```php
arch()->preset()->php();
arch()->preset()->security();
arch()->preset()->strict();
arch()->preset()->relaxed();
```

## Mutation testing

Mutation testing checks whether your tests detect intentional code mutations rather than merely executing lines.

Use `covers()` or `mutates()` to target the code under test, then run mutation testing.

```php
covers(TodoController::class);

it('lists todos', function () {
    expect(fetchTodos())->toBeArray();
});
```

```bash
./vendor/bin/pest --mutate
./vendor/bin/pest --mutate --parallel
./vendor/bin/pest --mutate --min=80
./vendor/bin/pest --mutate --covered-only
```

Useful options include `--id`, `--bail`, `--retry`, `--clear-cache`, `--no-cache`, `--everything`, `--stop-on-uncovered`, and `--stop-on-untested`.

Use `@pest-mutate-ignore` only for lines that should genuinely be excluded from mutation generation.

## Browser testing (Pest 4)

Browser testing is the headline Pest 4 feature. Use it when you need real-browser confidence rather than controller-level confidence. It is Playwright-based — modern, fast, and reliable.

### Installation

```bash
composer require pestphp/pest-plugin-browser --dev
npm install playwright@latest
npx playwright install
```

Add `tests/Browser/Screenshots` to `.gitignore`.

### Pest.php browser configuration

```php
// tests/Pest.php
pest()->browser()->timeout(10000);       // default element wait (ms)
pest()->browser()->inFirefox();          // or ->inSafari()
pest()->browser()->headed();             // run headed by default
pest()->browser()->userAgent('Custom');  // override default UA
pest()->browser()->withHost('sub.localhost'); // subdomain testing
```

### Navigation

```php
$page = visit('/');                        // navigate to URL in a real browser
$page->navigate('/about')->assertSee('About'); // navigate within the same browser context
```

Visit multiple pages at once:

```php
$pages = visit(['/', '/about', '/contact']);
$pages->assertNoSmoke();

[$home, $about, $contact] = $pages;
$home->assertSee('Welcome');
```

### Devices, dark mode, and viewport

```php
$page = visit('/')->on()->mobile();          // mobile viewport
$page = visit('/')->on()->desktop();         // desktop viewport (default)
$page = visit('/')->on()->tablet();          // tablet viewport
$page = visit('/')->on()->iPhone14Pro();     // specific device
$page = visit('/')->on()->macbook14();       // specific device
$page = visit('/')->inDarkMode();            // dark color scheme
$page = visit('/')->inLightMode();           // light color scheme (default)
```

### Per-visit configuration

```php
$page = visit('/')->geolocation(39.399872, -8.224454); // geo spoof
$page = visit('/')->withLocale('fr-FR');                // locale
$page = visit('/')->withTimezone('America/New_York');   // timezone
$page = visit('/')->withUserAgent('Googlebot');         // UA override
$page = visit('/')->withHost('sub.localhost');           // host override
$page = visit('/')->resize(1280, 720);                  // window size
```

### Locating elements

Pest uses a simple selector syntax that applies to `click`, `type`, `hover`, and other interactions:

```php
$page->click('Login');            // text match
$page->click('.btn-primary');     // CSS class
$page->click('@login');           // data-test attribute shorthand
$page->click('#submit-button');   // ID selector
```

### Element interactions

```php
// Clicking and pressing
$page->click('Login');
$page->click('#button', options: ['clickCount' => 2]);
$page->press('Submit');
$page->pressAndWaitFor('Submit', 2);       // press and wait seconds

// Typing and keyboard
$page->type('email', 'user@example.com');
$page->typeSlowly('email', 'user@example.com'); // realistic speed
$page->append('description', ' more text');      // append without clearing
$page->clear('search');                          // clear a field
$page->keys('input[name=password]', 'secret');
$page->keys('input[name=password]', ['{Control}', 'a']); // keyboard shortcuts
$page->withKeyDown('Shift', function () use ($page): void {
    $page->keys('#input', ['KeyA', 'KeyB', 'KeyC']); // writes "ABC"
});

// Selection and form controls
$page->select('country', 'US');
$page->select('interests', ['music', 'sports']); // multiple select
$page->radio('size', 'large');
$page->check('terms');
$page->check('color', 'blue');                    // checkbox with value
$page->uncheck('newsletter');

// File uploads
$page->attach('avatar', '/path/to/image.jpg');

// Drag and hover
$page->drag('#item', '#target');
$page->hover('#tooltip-trigger');

// Form submission
$page->submit();                                  // submit first form on page

// Iframes
use Pest\Browser\Api\PendingAwaitablePage;
$page->withinIframe('.iframe-container', function (PendingAwaitablePage $page) {
    $page->type('frame-input', 'Hello')
         ->click('frame-button');
});
```

### Reading page state

```php
$text = $page->text('.header');                    // get element text
$alt  = $page->attribute('img', 'alt');            // get attribute value
$val  = $page->value('input[name=email]');         // get input value
$html = $page->content();                          // full page HTML
$url  = $page->url();                              // current page URL
$result = $page->script('document.title');         // execute JavaScript
```

### Waiting

```php
$page->wait(2);          // pause for 2 seconds
$page->waitForKey();     // open URL in browser and wait for key press (debugging)
```

### Element assertions

```php
$page->assertSee('Welcome');
$page->assertDontSee('Error');
$page->assertSeeIn('.header', 'Welcome');
$page->assertDontSeeIn('.error', 'Error');
$page->assertSeeAnythingIn('.content');
$page->assertSeeNothingIn('.empty');
$page->assertCount('.item', 5);
$page->assertTitle('Home Page');
$page->assertTitleContains('Home');
$page->assertSourceHas('<h1>Welcome</h1>');
$page->assertSourceMissing('<div class="error">');
$page->assertSeeLink('About Us');
$page->assertDontSeeLink('Admin Panel');
$page->assertScript('document.title', 'Home Page');
```

### Form state assertions

```php
$page->assertChecked('terms');
$page->assertNotChecked('newsletter');
$page->assertIndeterminate('partial-selection');
$page->assertRadioSelected('size', 'large');
$page->assertRadioNotSelected('size', 'small');
$page->assertSelected('country', 'US');
$page->assertNotSelected('country', 'UK');
$page->assertValue('input[name=email]', 'test@example.com');
$page->assertValueIsNot('input[name=email]', 'wrong@example.com');
```

### Attribute assertions

```php
$page->assertAttribute('img', 'alt', 'Profile Picture');
$page->assertAttributeMissing('button', 'disabled');
$page->assertAttributeContains('div', 'class', 'container');
$page->assertAttributeDoesntContain('div', 'class', 'hidden');
$page->assertAriaAttribute('button', 'label', 'Close');
$page->assertDataAttribute('div', 'id', '123');
```

### Visibility and state assertions

```php
$page->assertVisible('.alert');
$page->assertPresent('form');
$page->assertNotPresent('.error-message');
$page->assertMissing('.hidden-element');
$page->assertEnabled('email');
$page->assertDisabled('submit');
$page->assertButtonEnabled('Save');
$page->assertButtonDisabled('Submit');
```

### URL assertions

```php
$page->assertUrlIs('https://example.com/home');
$page->assertSchemeIs('https');
$page->assertSchemeIsNot('http');
$page->assertHostIs('example.com');
$page->assertHostIsNot('wrong.com');
$page->assertPortIs('443');
$page->assertPortIsNot('8080');
$page->assertPathIs('/dashboard');
$page->assertPathIsNot('/login');
$page->assertPathBeginsWith('/users');
$page->assertPathEndsWith('/profile');
$page->assertPathContains('settings');
$page->assertQueryStringHas('page');
$page->assertQueryStringHas('page', '2');
$page->assertQueryStringMissing('token');
$page->assertFragmentIs('section-2');
$page->assertFragmentBeginsWith('section');
$page->assertFragmentIsNot('wrong');
```

### Console, smoke, and accessibility assertions

```php
$page->assertNoSmoke();                   // no JS errors + no console logs
$page->assertNoConsoleLogs();
$page->assertNoJavaScriptErrors();
$page->assertNoAccessibilityIssues();     // level 1 (serious) by default
$page->assertNoAccessibilityIssues(0);    // level 0 = critical only
$page->assertNoAccessibilityIssues(2);    // level 2 = moderate
$page->assertNoAccessibilityIssues(3);    // level 3 = minor
```

Accessibility levels: 0 = critical, 1 = serious (default), 2 = moderate, 3 = minor.

### Screenshot and visual regression

```php
$page->assertScreenshotMatches();
$page->assertScreenshotMatches(true, true);  // full page, show diff

$page->screenshot();
$page->screenshot(fullPage: true);
$page->screenshot(filename: 'custom-name');
$page->screenshotElement('#my-element');
```

### Debugging browser tests

```php
$page->debug();    // limits to this test (like only()), pauses, opens browser
$page->tinker();   // opens Tinker session in the current page context
```

```bash
./vendor/bin/pest --debug           # headed mode, pause on failure
./vendor/bin/pest --headed          # open browser window
./vendor/bin/pest --browser=firefox # run in firefox
./vendor/bin/pest --browser=safari  # run in safari
./vendor/bin/pest --parallel        # parallel browser tests
```

### When to use browser tests

Use browser tests for:

- end-to-end user flows (sign in, checkout, multi-step forms)
- smoke checks across many routes
- accessibility issue detection
- console error and JavaScript error detection
- screenshot-based visual regression
- multi-browser and multi-device verification
- iframe and third-party widget interaction

Do NOT use browser tests when a unit or feature test gives the same confidence faster.

## Stress testing

Use stress testing when you need to measure response latency, error rates, and concurrency behavior for an endpoint or service. Uses k6 behind the scenes.

Install the plugin:

```bash
composer require pestphp/pest-plugin-stressless --dev
```

### Quick terminal-driven stress test

```bash
./vendor/bin/pest stress example.com --duration=5 --concurrency=5
```

Supports HTTP methods and payloads from the CLI:

```bash
./vendor/bin/pest stress example.com/articles --get
./vendor/bin/pest stress example.com/articles --post='{"name": "Nuno"}'
./vendor/bin/pest stress example.com/articles/1 --patch='{"name": "Nuno"}'
./vendor/bin/pest stress example.com/articles/1 --put='{"name": "Nuno"}'
./vendor/bin/pest stress example.com/articles/1 --delete
./vendor/bin/pest stress example.com/articles --head
./vendor/bin/pest stress example.com/articles --options
```

### Expectation-driven stress test

```php
use function Pest\Stressless\stress;

it('keeps median latency under 100ms', function () {
    $result = stress('https://example.com/health')
        ->concurrently(requests: 2)
        ->for(5)
        ->seconds()
        ->get();

    expect($result->requests()->duration()->med())->toBeLessThan(100);
    expect($result->requests()->failed()->count())->toBe(0);
});
```

### HTTP methods in code

```php
$result = stress('example.com/articles')->get();
$result = stress('example.com/articles')->post(['name' => 'Nuno']);
$result = stress('example.com/articles/1')->put(['name' => 'Nuno']);
$result = stress('example.com/articles/1')->patch(['name' => 'Nuno']);
$result = stress('example.com/articles/1')->delete();
$result = stress('example.com/articles')->head();
$result = stress('example.com/articles')->options();
```

### Custom headers

```php
$result = stress('example.com/api')
    ->headers(['Authorization' => 'Bearer SecretToken'])
    ->get();
```

### Available metrics

```php
// Request duration (ms): med(), min(), max(), p90(), p95()
$result->requests()->duration()->med();
$result->requests()->duration()->p90();
$result->requests()->duration()->p95();

// Request counts and rates
$result->requests()->count();
$result->requests()->rate();              // requests per second
$result->requests()->failed()->count();
$result->requests()->failed()->rate();

// TTFB (ms): med(), min(), max(), p90(), p95()
$result->requests()->ttfb()->duration()->med();

// DNS lookup (ms)
$result->requests()->dnsLookup()->duration()->med();

// TLS handshaking (ms)
$result->requests()->tlsHandshaking()->duration()->med();

// Download: duration (ms), data count (bytes), data rate (bytes/s)
$result->requests()->download()->duration()->med();
$result->requests()->download()->data()->count();
$result->requests()->download()->data()->rate();

// Upload: duration (ms), data count (bytes), data rate (bytes/s)
$result->requests()->upload()->duration()->med();
$result->requests()->upload()->data()->count();
$result->requests()->upload()->data()->rate();

// Test run info
$result->testRun()->concurrency();
$result->testRun()->duration();
```

### Debugging stress results

```php
$result = stress('example.com')->dd();        // dump and die
$result = stress('example.com')->dump();      // dump and continue
$result = stress('example.com')->verbosely(); // verbose output
```

Use stress tests for:

- endpoint latency budgets (median, p90, p95)
- burst or sustained concurrency checks
- failure-rate regression checks
- TTFB, download, upload, or DNS metrics when performance matters

Do not use stress tests as casual local checks against systems that cannot tolerate the configured load.

## Running tests

```bash
./vendor/bin/pest
./vendor/bin/pest tests/Unit
./vendor/bin/pest --filter="Calculator"
./vendor/bin/pest --parallel
./vendor/bin/pest --coverage
./vendor/bin/pest --coverage --min=80
./vendor/bin/pest --type-coverage
./vendor/bin/pest --profile
./vendor/bin/pest --bail
./vendor/bin/pest --retry
./vendor/bin/pest --ci
./vendor/bin/pest --shard=1/4
./vendor/bin/pest --shard=1/4 --parallel
./vendor/bin/pest --profanity
```

Pest 4 test sharding is especially useful for large suites and browser-heavy CI runs.

## Profanity checking

Pest 4 can scan source files for profane words.

```bash
composer require pestphp/pest-plugin-profanity --dev
./vendor/bin/pest --profanity
```

Files containing profanity are highlighted with line numbers and the detected words. Useful for maintaining a professional codebase in collaborative environments.

## Conditional skipping

Skip tests based on where they run:

```php
it('requires a real browser', function () {
    // browser or integration test
})->skipLocally();

it('only runs locally', function () {
    // test that should not run in CI
})->skipOnCi();
```

Use `skipLocally()` for tests that need CI infrastructure (browsers, services). Use `skipOnCi()` for tests that need a local environment (manual debugging, local-only services).

Other skip and filter modifiers:

```php
->skip('Reason for skipping');
->skip(PHP_OS_FAMILY === 'Windows');
->only();              // run only this test (like debug isolation)
->group('slow');       // assign to a group
->todo();              // mark as pending implementation
```

## Snapshot testing

Snapshot testing captures expected output and compares against it on future runs.

```php
expect($html)->toMatchSnapshot();
expect($json)->toMatchSnapshot();
```

If snapshot names change during a Pest 4 upgrade, regenerate them:

```bash
./vendor/bin/pest --update-snapshots
```

## CI configuration

### GitHub Actions with sharding

```yaml
strategy:
  matrix:
    shard: [1, 2, 3, 4]

name: Tests (Shard ${{ matrix.shard }}/4)

steps:
  - name: Run tests
    run: ./vendor/bin/pest --parallel --shard=${{ matrix.shard }}/4
```

### GitHub Actions with browser tests

Add these steps to install Playwright in CI:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: lts/*

- name: Install dependencies
  run: npm ci

- name: Install Playwright Browsers
  run: npx playwright install --with-deps
```

Combine sharding and browser testing for large suites:

```bash
./vendor/bin/pest --shard=1/4 --parallel
```

## Pest 4 upgrade checklist

- Upgrade `pestphp/pest` and official Pest plugins to `^4.0`.
- Confirm the project runs on PHP 8.3+.
- Review PHPUnit 12 compatibility, including `phpunit.xml` behavior and the [PHPUnit 12 changelog](https://github.com/sebastianbergmann/phpunit/blob/12.0.0/ChangeLog-12.0.md).
- Re-run snapshots with `--update-snapshots` if snapshot names changed.
- Remove reliance on archived Watch or Faker plugins.
- If browser testing is adopted, install the browser plugin and Playwright runtime.
- If profanity checking is desired, install `pestphp/pest-plugin-profanity`.
- Consider adding `skipLocally()` or `skipOnCi()` to environment-specific tests.
- Update CI pipelines with Playwright setup and sharding matrix if using browser tests.

## Anti-patterns: never do these

- Do not write production code first and invent tests afterward.
- Do not stop at `assertStatus(200)` when you can assert behavior, structure, content, or side effects.
- Do not test private implementation details instead of observable behavior.
- Do not mark tests skipped just to force a green build.
- Do not write giant tests that validate multiple unrelated behaviors.
- Do not mock the class under test; mock dependencies only.
- Do not ignore Mockery cleanup.
- Do not delete existing tests without explicit approval — tests are production-critical code.
- Do not use browser tests where a fast unit or feature test gives the same confidence.
- Do not use stress tests as casual local checks against systems that cannot tolerate the configured load.
- Do not enable sharding or parallelism without verifying test isolation first.

## Output checklist

Every testing task should leave the codebase with:

- Test files in the correct directory (`Unit/`, `Feature/`, `Browser/`, `Arch/`).
- `expect()`-first assertions unless PHPUnit assertions are clearly justified.
- One behavior per test.
- Coverage for happy path, failure path, and edge cases.
- Datasets for repetitive input matrices.
- Mocks only for external dependencies.
- The right test type for the job: unit, feature, browser, arch, mutation, stress, or snapshot.
- Browser tests with appropriate assertions (smoke, accessibility, visual regression) when applicable.
- A green relevant test run before finishing.

## Common pitfalls

- Copy-pasting near-identical tests instead of using datasets.
- Reaching for browser tests before lower-cost tests establish the same guarantee.
- Treating mutation score as a vanity metric instead of investigating untested mutations.
- Enabling sharding or parallelism without verifying test isolation.
- Forgetting that browser and stress testing require extra plugins and runtime dependencies.
- Forgetting `npx playwright install --with-deps` in CI for browser tests.
- Not using `skipLocally()` or `skipOnCi()` for environment-specific tests.
- Running stress tests against production systems or systems that cannot handle the load.
- Missing the `intl` PHP extension when using `toHaveSuspiciousCharacters()`.

## References

Read `references/expectations.md` for the expectations API, modifiers, custom expectations, and architectural-expectation notes relevant to Pest 4.