# Multiple Ruby Support

Starting with Rubber 2.6.0, Rubber now has the ability to install multiple Ruby versions.  Historically the expectation was that you would use the same version of Ruby throughout your cluster, so we limited the scope of Rubber.  There are, however, cases where having multiple versions in use for different tasks can be valuable.  In particular, being able to have multiple Ruby versions installed can be helpful for our continuous integration templates.

## Configuration

If you `bundle exec rubber vulcanize base` you'll see the new changes.  While long-standing Rubber configuration changes need to be made to support this, the changes should be straightforward.  We've also taken effort to retain backwards compatibility with existing projects throughout the life of Rubber 2.x.

Key changes:

- rubber.yml no longer has any gem configuration.  This has been moved to rubber-ruby.yml
- rubber-ruby.yml now takes a list of `ruby_versions` as well as a `default_ruby_version` and a `base_ruby_path` as a common Ruby installation target.
- The `gems` list is now a hash, keyed by the Ruby version number.  The special key `default` will install gems across all versions.

## Usage

By default, the `default_ruby_version` will be used for all Ruby operations.  Capistrano command invocations -- which drive Rubber's remote system administration -- can be configured to use a different Ruby version by passing the `:env` options hash value.  This key accepts as its value another hash of environment value pairs.  As an example:

```
task :test_ruby do
  rsudo "echo `bundle --version`", :env => { 'RUBY_VERSION' => '2.0.0-p247' }
end
```

will use Ruby 2.0.0-p247 for that rsudo operations and any sub-shells spawned by any commands in that rsudo call.  When the `:env` value is omitted, the default Ruby version will be used, just as the case is with all previous versions of Rubber.