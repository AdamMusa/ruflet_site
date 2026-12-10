# Installation

Ruflet requires Ruby 3.1 or newer and installs through RubyGems:

```bash
gem install ruflet
ruflet --version
```

Use `ruflet doctor` to inspect the local Ruby, Flutter, template, and platform
tooling:

```bash
ruflet doctor
ruflet doctor --fix
```

`--fix` downloads or installs supported missing tooling. Android, Apple, and
desktop builds can still require platform-specific SDKs, signing, or system
packages.

## Mobile development client

Install Ruflet Explorer to connect to `ruflet run` during mobile development.
To download it, head to your platform's store:

- ![iOS](/assets/platform_ios.svg) **iOS:** [Ruflet Explorer on the App Store](https://apps.apple.com/us/app/ruflet-explorer/id6762528151)
- ![Android](/assets/platform_android.svg) **Android:** [Ruflet Explorer on Google Play](https://play.google.com/store/apps/details?id=com.izeesoft.rufletexplorer)

You do not need Ruflet Explorer for `--web`, `--desktop`, or packaged builds.

## Project dependencies

Projects created by `ruflet new` use Bundler and include the runtime gems in
their `Gemfile`. Install dependencies once, then run Ruflet commands directly:

```bash
bundle install
ruflet run main.rb
```
