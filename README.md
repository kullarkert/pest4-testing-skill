# PestPHP 4 Testing Skill

A framework-agnostic PestPHP 4 testing skill for AI-assisted development. It helps an agent write, review, run, debug, and upgrade PHP tests using modern Pest 4 workflows.

## What This Is

This repository is a standalone skill package centered on Pest 4 testing guidance. The main skill definition lives in `SKILL.md`, with a supporting expectations reference in `references/expectations.md`.

The package is intentionally framework-agnostic. It defaults to plain PHP guidance, but it also covers Pest 4 features that often matter in real projects, including browser testing, mutation testing, architecture testing, stress testing, sharding, and type coverage.

## What It Covers

- TDD workflow: RED -> GREEN -> REFACTOR
- Unit, feature, browser, architecture, mutation, and stress testing
- Pest expectation API and higher-order expectations
- Datasets, hooks, and suite configuration in `tests/Pest.php`
- Mocking with Mockery
- Pest 4 browser testing with Playwright
- Smoke testing, accessibility checks, and visual regression checks
- Stress testing with the Stressless plugin
- Test sharding and type coverage guidance
- Pest 4 upgrade considerations from Pest 3

## Repository Structure

```text
pest4-testing-skill/
├── SKILL.md
├── references/
│   └── expectations.md
├── README.md
└── LICENSE
```

## Intended Audience

This package is for AI coding assistants or developer workflows that need a concise, opinionated Pest 4 testing playbook instead of generic testing advice.

## Key Pest 4 Additions Reflected Here

- Browser testing via `pestphp/pest-plugin-browser`
- Smoke testing with `assertNoSmoke()`
- Visual regression with `assertScreenshotMatches()`
- Stress testing via `pestphp/pest-plugin-stressless`
- Test sharding with `--shard`
- Faster type coverage workflows
- PHPUnit 12 baseline and PHP 8.3+ requirement

## References

- [Pest Documentation](https://pestphp.com/docs)
- [Pest v4 Release Notes](https://pestphp.com/docs/pest-v4-is-here-now-with-browser-testing)
- [Mockery Documentation](https://docs.mockery.io/)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.