# Awesome PHPStan [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<a href="https://phpstan.org"><img src="https://i.imgur.com/WaRKPlC.png" width="150" align="right" alt="PHPStan"></a>

> [PHPStan](https://phpstan.org) is a static analysis tool for PHP that finds bugs in code without running it.

Extensions teach PHPStan about frameworks and libraries or add new rules, and other tools use its analysis engine under the hood. Only maintained projects that support PHPStan 2 are listed.

## Contents

- [Essentials](#essentials)
- [Frameworks](#frameworks)
  - [Laravel](#laravel)
  - [Symfony](#symfony)
  - [Yii](#yii)
  - [Other Frameworks](#other-frameworks)
- [CMS and E-Commerce](#cms-and-e-commerce)
  - [WordPress](#wordpress)
  - [Other Platforms](#other-platforms)
- [Libraries](#libraries)
- [Database](#database)
- [Templates](#templates)
- [Testing](#testing)
- [Code Quality](#code-quality)
- [Architecture](#architecture)
- [Utilities](#utilities)
- [Error Formatters](#error-formatters)
- [Integrations](#integrations)
- [Related Tools](#related-tools)
- [Resources](#resources)
  - [Documentation](#documentation)
  - [Articles](#articles)
  - [Community](#community)

## Essentials

- [phpstan/phpstan](https://github.com/phpstan/phpstan) - Static analyzer itself, with rule levels from 0 to 10.
- [phpstan/extension-installer](https://github.com/phpstan/extension-installer) - Composer plugin that registers installed extensions automatically.
- [phpstan/phpdoc-parser](https://github.com/phpstan/phpdoc-parser) - Parser for PHPDoc types, including generics, array shapes, and conditional types.

## Frameworks

### Laravel

- [larastan/larastan](https://github.com/larastan/larastan) - Laravel extension that understands Eloquent models, facades, the service container, and other framework magic.
- [calebdw/phpstan-laravel](https://github.com/calebdw/phpstan-laravel) - Alternative Laravel extension that boots the application and scans the database schema during analysis.
- [calebdw/larastan-livewire](https://github.com/calebdw/larastan-livewire) - Livewire support for Larastan, including computed properties.
- [canvural/larastan-strict-rules](https://github.com/canvural/larastan-strict-rules) - Extra strict and opinionated rules for Laravel applications.

### Symfony

- [phpstan/phpstan-symfony](https://github.com/phpstan/phpstan-symfony) - Symfony extension that resolves container services, console input, and request types, and reports unknown or private services.
- [kocal/phpstan-symfony-ux](https://github.com/Kocal/phpstan-symfony-ux) - Rules for Symfony UX Twig and Live components.

### Yii

- [mspirkov/yii2-phpstan](https://github.com/mspirkov/yii2-phpstan) - Yii2 rules and type extensions that account for framework-specific features and improve code quality.
- [yii2-extensions/phpstan](https://github.com/yii2-extensions/phpstan) - Yii2 extension with type inference for application components and ActiveRecord, plus opt-in rules for configuration arrays.

### Other Frameworks

- [phpstan/phpstan-nette](https://github.com/phpstan/phpstan-nette) - Nette Framework class reflection extension and framework-specific rules.
- [cakedc/cakephp-phpstan](https://github.com/CakeDC/cakephp-phpstan) - CakePHP extension that resolves tables, components, helpers, and behaviors.
  <!--lint disable awesome-spell-check-->
- [codeigniter/phpstan-codeigniter](https://github.com/CodeIgniter/phpstan-codeigniter) - CodeIgniter 4 type inference and rules.
  <!--lint enable awesome-spell-check-->
- [slam/phpstan-laminas-framework](https://github.com/Slamdunk/phpstan-laminas-framework) - Laminas extension for the service manager, controller plugins, and MVC magic methods.

## CMS and E-Commerce

### WordPress

- [szepeviktor/phpstan-wordpress](https://github.com/szepeviktor/phpstan-wordpress) - WordPress extension that loads core stubs, adds dynamic return types, and validates docblocks of `apply_filters()` and `do_action()` calls.
- [johnbillion/wp-compat](https://github.com/johnbillion/wp-compat) - Verifies that a plugin or theme remains compatible with its minimum supported WordPress version.
- [php-stubs/wordpress-stubs](https://github.com/php-stubs/wordpress-stubs) - WordPress core function and class declarations for static analysis.
- [php-stubs/woocommerce-stubs](https://github.com/php-stubs/woocommerce-stubs) - WooCommerce function and class declarations for static analysis.
- [php-stubs/acf-pro-stubs](https://github.com/php-stubs/acf-pro-stubs) - Advanced Custom Fields PRO declarations for static analysis.
- [php-stubs/wp-cli-stubs](https://github.com/php-stubs/wp-cli-stubs) - WP-CLI function and class declarations for static analysis.

### Other Platforms

- [mglaman/phpstan-drupal](https://github.com/mglaman/phpstan-drupal) - Drupal extension that discovers modules and themes, adds types for services and entities, and reports Drupal-specific deprecations.
- [bitexpert/phpstan-magento](https://github.com/bitExpert/phpstan-magento) - Magento 2 extension that generates factories and proxies and resolves magic methods.
- [saschaegerer/phpstan-typo3](https://github.com/sascha-egerer/phpstan-typo3) - TYPO3 CMS class reflection extension and framework-specific rules.
- [FriendsOfREDAXO/rexstan](https://github.com/FriendsOfREDAXO/rexstan) - REDAXO add-on that runs PHPStan from the CMS backend.

## Libraries

- [phpstan/phpstan-webmozart-assert](https://github.com/phpstan/phpstan-webmozart-assert) - Type narrowing for `webmozart/assert` assertions.
- [phpstan/phpstan-beberlei-assert](https://github.com/phpstan/phpstan-beberlei-assert) - Type narrowing for `beberlei/assert` assertions.
- [php-standard-library/phpstan-extension](https://github.com/php-standard-library/phpstan-extension) - Type inference for PHP Standard Library (PSL) types and assertions.
- [thecodingmachine/phpstan-safe-rule](https://github.com/thecodingmachine/phpstan-safe-rule) - Reports native functions that should be replaced by their `thecodingmachine/safe` counterparts.
- [staabm/phpstan-psr3](https://github.com/staabm/phpstan-psr3) - Reports misuse and security risks in PSR-3 logger calls, including Monolog and Laravel.
- [struggle-for-php/sfp-phpstan-psr-log](https://github.com/struggle-for-php/sfp-phpstan-psr-log) - Extra strict rules for PSR-3 log messages, placeholders, and context.
- [timeweb/phpstan-enum](https://github.com/timeweb/phpstan-enum) - Class reflection extension for `myclabs/php-enum`.
- [rikudou/aws-sdk-phpstan](https://github.com/RikudouSage/AwsSdkPhpstan) - Precise return types for AWS SDK for PHP API calls.

## Database

- [phpstan/phpstan-doctrine](https://github.com/phpstan/phpstan-doctrine) - Doctrine extension that validates DQL and infers types for repositories, query builders, and query results.
- [staabm/phpstan-dba](https://github.com/staabm/phpstan-dba) - Detects errors in SQL queries and infers result set types for PDO, mysqli, and Doctrine DBAL.
- [phpstan/phpstan-dibi](https://github.com/phpstan/phpstan-dibi) - Dibi extension for fluent query methods and dynamic row properties.

## Templates

- [tomasvotruba/bladestan](https://github.com/bladestan/bladestan) - Analyzes Laravel Blade templates.
- [twigstan/twigstan](https://github.com/twigstan/twigstan) - Analyzes Twig templates by compiling them to PHP and reporting errors at the original template lines.
- [efabrica/phpstan-latte](https://github.com/efabrica-team/phpstan-latte) - Analyzes compiled Nette Latte templates.

## Testing

- [phpstan/phpstan-phpunit](https://github.com/phpstan/phpstan-phpunit) - PHPUnit extension for mock object types, type narrowing in assertions, and detection of always-true asserts.
- [phpstan/phpstan-mockery](https://github.com/phpstan/phpstan-mockery) - Mockery extension for mock object types.
- [jangregor/phpstan-prophecy](https://github.com/Jan0707/phpstan-prophecy) - Prophecy extension for test double types.

## Code Quality

- [phpstan/phpstan-strict-rules](https://github.com/phpstan/phpstan-strict-rules) - Extra strict and opinionated rules from the PHPStan core team.
- [phpstan/phpstan-deprecation-rules](https://github.com/phpstan/phpstan-deprecation-rules) - Reports usage of deprecated classes, methods, properties, constants, and traits.
- [shipmonk/dead-code-detector](https://github.com/shipmonk-rnd/dead-code-detector) - Finds unused classes, methods, properties, and constants, including dead cycles, and can remove them automatically.
- [tomasvotruba/type-coverage](https://github.com/TomasVotruba/type-coverage) - Requires minimal type declaration coverage for parameters, return types, properties, and constants.
- [tomasvotruba/cognitive-complexity](https://github.com/TomasVotruba/cognitive-complexity) - Limits cognitive complexity of classes and methods.
- [ergebnis/phpstan-rules](https://github.com/ergebnis/phpstan-rules) - Rules that enforce final classes, strict types, and no nullable parameters, and forbid `eval`, `compact()`, and `switch`.
- [shipmonk/phpstan-rules](https://github.com/shipmonk-rnd/phpstan-rules) - Extra strict rules, such as comparing only comparable types and enforcing generics on backed enums.
- [symplify/phpstan-rules](https://github.com/symplify/phpstan-rules) - Practical rules for Symfony, Doctrine, PHPUnit, and plain PHP.
- [thecodingmachine/phpstan-strict-rules](https://github.com/thecodingmachine/phpstan-strict-rules) - Rules for exception handling, superglobals, and conditions based on TheCodingMachine best practices.
- [slam/phpstan-extensions](https://github.com/Slamdunk/phpstan-extensions) - Rules for unused variables, untyped closure parameters, `::class` notation, and other mistakes.
- [voku/phpstan-rules](https://github.com/voku/phpstan-rules) - Rules for conditions and operators that hide implicit type juggling.
- [roave/no-floaters](https://github.com/Roave/no-floaters) - Forbids floating-point operations where IEEE-754 rounding errors may occur.
- [sidz/phpstan-rules](https://github.com/sidz/phpstan-rules) - Detects magic numbers.
- [orrison/meliorstan](https://github.com/Orrison/MeliorStan) - Rules for code smells and naming conventions inspired by PHPMD.
- [staabm/phpstan-todo-by](https://github.com/staabm/phpstan-todo-by) - Reports TODO comments that have expired by date or version.

## Architecture

- [phpat/phpat](https://github.com/carlosas/phpat) - Architecture testing with dependency rules between layers, written as PHP tests.
- [spaze/phpstan-disallowed-calls](https://github.com/spaze/phpstan-disallowed-calls) - Disallows chosen functions, methods, constants, namespaces, attributes, and superglobals.
- [ekino/phpstan-banned-code](https://github.com/ekino/phpstan-banned-code) - Bans debug and non-standard code like `var_dump()`, `echo`, `eval`, and `exit`.
- [dave-liddament/phpstan-php-language-extensions](https://github.com/DaveLiddament/phpstan-php-language-extensions) - Enforces attributes such as `#[Friend]`, `#[Package]`, and `#[NamespaceVisibility]` that add visibility rules missing from PHP.
- [pb30/phpstan-composer-analysis](https://github.com/pb30/phpstan-composer-analysis) - Reports unused, shadow, and misplaced Composer dependencies via `shipmonk/composer-dependency-analyser`.

## Utilities

- [shipmonk/phpstan-baseline-per-identifier](https://github.com/shipmonk-rnd/phpstan-baseline-per-identifier) - Splits the baseline into one file per error identifier.
- [staabm/phpstan-baseline-analysis](https://github.com/staabm/phpstan-baseline-analysis) - Turns baseline files into trend reports to track technical debt over time.
- [kayw-geek/phpstan-type-trace](https://github.com/kayw-geek/phpstan-type-trace) - Shows where an inferred type comes from, step by step.

## Error Formatters

- [ticketswap/phpstan-error-formatter](https://github.com/TicketSwap/phpstan-error-formatter) - Minimalistic output with a clickable file and line link for every error.
- [yamadashy/phpstan-friendly-formatter](https://github.com/yamadashy/phpstan-friendly-formatter) - Shows a code frame around each error.
- [jbelien/phpstan-sarif-formatter](https://github.com/jbelien/phpstan-sarif-formatter) - SARIF output for GitHub code scanning and other SARIF consumers.

## Integrations

- [JetBrains/phpstorm-phpstan-plugin](https://github.com/JetBrains/phpstorm-phpstan-plugin) - Official PhpStorm plugin with on-the-fly highlighting and support for Docker and WSL interpreters.
- [SanderRonde/phpstan-vscode](https://github.com/SanderRonde/phpstan-vscode) - Visual Studio Code extension that highlights errors as you type and shows inferred types on hover.
- [emacs-php/phpstan.el](https://github.com/emacs-php/phpstan.el) - Emacs interface with a Flycheck checker.
- [OskarStark/phpstan-ga](https://github.com/OskarStark/phpstan-ga) - GitHub Action that runs PHPStan in Docker.
- [php-actions/phpstan](https://github.com/php-actions/phpstan) - GitHub Action that runs PHPStan with configurable PHP and PHPStan versions.

## Related Tools

- [rector/rector](https://github.com/rectorphp/rector) - Automated refactoring and upgrade tool that relies on PHPStan for type inference.
- [infection/infection](https://github.com/infection/infection) - Mutation testing framework that can run PHPStan to kill mutants that escape the test suite.

## Resources

### Documentation

- [Getting Started](https://phpstan.org/user-guide/getting-started) - Installation, first run, and basic configuration.
- [Rule Levels](https://phpstan.org/user-guide/rule-levels) - What each level from 0 to 10 checks.
- [PHPDoc Types](https://phpstan.org/writing-php-code/phpdoc-types) - Reference for every supported type, including generics and array shapes.
- [The Baseline](https://phpstan.org/user-guide/baseline) - Adopting higher levels in existing projects by recording current errors.
- [Developing Extensions](https://phpstan.org/developing-extensions/extension-types) - Overview of extension types for custom rules and type inference.
- [Extension Library](https://phpstan.org/user-guide/extension-library) - Official catalog of extensions.
- [Playground](https://phpstan.org/try) - Runs PHPStan in the browser and shares snippets.

### Articles

- [Generics in PHP Using PHPDocs](https://phpstan.org/blog/generics-in-php-using-phpdocs) - Introduction to `@template` and generic types.
- [Generics By Examples](https://phpstan.org/blog/generics-by-examples) - Common generic patterns with ready-to-use code.
- [What's Up With @template-covariant?](https://phpstan.org/blog/whats-up-with-template-covariant) - Variance of generic types explained.
- [Bring Your Exceptions Under Control With @throws](https://phpstan.org/blog/bring-your-exceptions-under-control) - Checked and unchecked exceptions in PHPStan.
- [Solving "No Value Type Specified in Iterable Type"](https://phpstan.org/blog/solving-phpstan-no-value-type-specified-in-iterable-type) - Fixing one of the most common errors at level 6.
- [Preprocessing the AST for Custom Rules](https://phpstan.org/blog/preprocessing-ast-for-custom-rules) - Using node visitors to give custom rules more context.
- [Using RuleErrorBuilder](https://phpstan.org/blog/using-rule-error-builder) - Enriching errors reported by custom rules.

### Community

- [GitHub Discussions](https://github.com/phpstan/phpstan/discussions) - Questions, ideas, and help from the community.
- [Blog](https://phpstan.org/blog) - Release announcements and articles from the PHPStan team.

## Contributing

Contributions are welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
