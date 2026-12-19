<div align="center">

# GemfileParser

<p align="center">
  <a href="https://rubygems.org/gems/gemfile_parser"><img src="https://img.shields.io/gem/v/gemfile_parser?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/gemfile_parser"><img src="https://img.shields.io/gem/dt/gemfile_parser?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="gemfile_parser.gemspec"><img src="https://img.shields.io/badge/Ruby-2.7%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.7.0"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/gemfile_parser/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/gemfile_parser/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/gemfile_parser/issues"><img src="https://img.shields.io/github/issues/ydah/gemfile_parser?style=flat-square&amp;label=issues" alt="Open issues"></a>
  <a href="https://codeclimate.com/github/ydah/gemfile_parser/maintainability"><img src="https://api.codeclimate.com/v1/badges/88f18df50b88c8ec2cd0/maintainability" alt="Maintainability"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#development">Development</a> · <a href="#contributing">Contributing</a> · <a href="#license">License</a>
</p>

</div>

A simple Gemfile parser.

## Installation

Install the gem and add to the application's Gemfile by executing:

```command
bundle add gemfile_parser
```

If bundler is not being used to manage dependencies, install the gem by executing:

```command
gem install gemfile_parser
```

## Usage

```console
$ gemfile_parser
Commands:
  gemfile_parser groups          # Obtains the group(s) to which the specified Gem belongs.
  gemfile_parser help [COMMAND]  # Describe available commands or one specific command
```

### groups

```console
Usage:
  gemfile_parser groups

Options:
  [--ignore], [--no-ignore]  
  [--delimiter=DELIMITER]    
                             # Default: ' '

Obtains the group(s) to which the specified Gem belongs.
```

## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`. To release a new version, update the version number in `version.rb`, and then run `bundle exec rake release`, which will create a git tag for the version, push git commits and the created tag, and push the `.gem` file to [rubygems.org](https://rubygems.org).

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/ydah/gemfile_parser. This project is intended to be a safe, welcoming space for collaboration, and contributors are expected to adhere to the [code of conduct](https://github.com/ydah/gemfile_parser/blob/main/CODE_OF_CONDUCT.md).

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).

## Code of Conduct

Everyone interacting in the GemfileParser project's codebases, issue trackers, chat rooms and mailing lists is expected to follow the [code of conduct](https://github.com/ydah/gemfile_parser/blob/main/CODE_OF_CONDUCT.md).
