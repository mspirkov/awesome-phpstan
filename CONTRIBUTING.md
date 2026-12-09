# Contribution Guidelines

Please note that this project is released with a [Contributor Code of Conduct](https://www.contributor-covenant.org/version/3/0/code_of_conduct/). By participating in this project you agree to abide by its terms.

## Inclusion criteria

A project can be added if it:

- Is a PHPStan extension, a tool built on PHPStan, or an integration of PHPStan with other software.
- Supports PHPStan 2.
- Is actively maintained: not archived, not marked as abandoned on Packagist, and updated within the last two years.
- Has documentation that explains installation and usage.
- Has at least 16 stars on GitHub.

## Adding an entry

- Search previous suggestions before making a new one, as yours may be a duplicate.
- Make an individual pull request for each suggestion.
- Add the entry at the bottom of the most relevant category.
- Use the following format: `- [vendor/package](https://github.com/vendor/repository) - Description.`
  - Use the Composer package name as the link text. If the project is not published on Packagist, use its GitHub `owner/repository` name.
  - Keep the description short, start it with a capital letter, and end it with a period.
  - Don't start the description with "A" or "An", and don't repeat the word "PHPStan" when it adds nothing.
- New categories or improvements to the existing categorization are welcome.
- Check your spelling and grammar.
- Make sure your text editor is set to remove trailing whitespace.
- The pull request and commit should have a useful title.
- Run [`awesome-lint`](https://github.com/sindresorhus/awesome-lint) and [`markdownlint`](https://github.com/DavidAnson/markdownlint-cli2) before opening a pull request: `npx awesome-lint` and `npx markdownlint-cli2 "*.md"`.

## Updating an entry

If a project is archived, abandoned, or no longer supports the current major version of PHPStan, open a pull request that removes it or replaces it with a maintained alternative.

Thank you for your suggestions!
