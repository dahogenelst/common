# LocomotiveCMS Common

[![CI](https://github.com/dahogenelst/common/actions/workflows/ci.yml/badge.svg)](https://github.com/dahogenelst/common/actions/workflows/ci.yml)

> **Modernized fork** of [locomotivecms/common](https://github.com/locomotivecms/common), one of the LocomotiveCMS gems
> kept up to date under [dahogenelst](https://github.com/dahogenelst): Ruby 3.3+ (tested on 3.3 and 4.0).
> **Alpha** (1.0.0.alpha1): in development, not used in production yet. Not published on rubygems.org: use it from GitHub.

# Description

The shared libraries (logger, notifier, core extensions) of the LocomotiveCMS gems: [Steam](https://github.com/dahogenelst/steam), [Wagon](https://github.com/dahogenelst/wagon) and the [Engine](https://github.com/dahogenelst/engine).

## Installation

Add this line to your application's Gemfile:

    gem 'locomotivecms_common', github: 'dahogenelst/common', tag: 'v1.0.0.alpha1'

And then execute:

    $ bundle

## Configuration

    Locomotive::Common.configure do |config|
      config.notifier = Locomotive::Common::Logger.setup(File.join(File.expand_path(File.dirname(__FILE__)), 'log', 'locomotivecms.log'))
    end

## Contributing

1. Fork it ( https://github.com/dahogenelst/common/fork )
2. Create your feature branch (`git checkout -b my-new-feature`)
3. Run the specs (`bundle exec rspec`)
4. Commit your changes (`git commit -am 'Add some feature'`)
5. Push to the branch (`git push origin my-new-feature`)
6. Create new Pull Request
