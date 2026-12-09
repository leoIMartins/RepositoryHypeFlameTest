# RepositoryHypeFlameTest

A Ruby-based browser test suite that validates article browsing behavior on [HypeFlame](https://hypeflame.blog/). The project uses Cucumber for behavior-driven scenarios, Capybara for browser interaction, Selenium WebDriver for browser automation, and RSpec expectations for assertions.

## Test Coverage

- Opens an article and verifies that its title is displayed.
- Scrolls down an article and uses the "back to top" action.

The scenarios are written in Portuguese in `features/specs/artigo.feature`.

## Prerequisites

- Ruby
- Bundler
- Chrome or Firefox, with a compatible WebDriver installed
- Internet access to reach `https://hypeflame.blog/`

## Installation

This repository uses the lowercase dependency file `gemfile`. Set it as the active Gemfile in your shell:

```bash
export BUNDLE_GEMFILE=gemfile
bundle install
```

## Running the Tests

Run the article scenario in Chrome:

```bash
bundle exec rake 'specs[-t @artigo,-p chrome]'
```

Run the "back to top" scenario in Chrome:

```bash
bundle exec rake 'specs[-t @voltar_ao_topo,-p chrome]'
```

The available browser profiles are configured in `cucumber.yaml`:

| Profile | Browser mode |
| --- | --- |
| `chrome` | Chrome |
| `firefox` | Firefox |
| `chrome_headless` | Chrome in headless mode |
| `firefox_headless` | Firefox in headless mode |

Replace `chrome` in the commands above with another profile when needed.

For example:

```bash
bundle exec rake 'specs[-t @artigo,-p chrome_headless]'
```

## Reports and Screenshots

HTML reports are generated in the `log/` directory. Each Rake task run creates a timestamped report, for example:

```text
log/report_2026-12-09T000000Z.html
```

When a scenario fails, the suite also saves a screenshot at `log/screenshot.png`.

## Project Structure

```text
features/
├── specs/             # Cucumber feature files
├── step_definitions/  # Step implementations
└── support/
    ├── env.rb         # Capybara and Selenium configuration
    ├── hooks.rb       # Before/after scenario hooks
    └── web/pages/     # Page objects
```
