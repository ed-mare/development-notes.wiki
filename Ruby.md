### Redefine Constant 

Get rid of the tiresome constant warnings. 
From https://stackoverflow.com/questions/3375360/how-to-redefine-a-ruby-constant-without-warning#3377188

```ruby 
module Constants

  def self.define(const, value)
    self.class.const_set(const, value) unless self.class.const_defined?(const)
  end

  def self.redefine(const, value)
    self.class.send(:remove_const, const) if self.class.const_defined?(const)
    self.class.const_set(const, value)
  end

end
```

## Rake 

- Ways to pass args: https://cobwwweb.com/4-ways-to-pass-arguments-to-a-rake-task  (ENV vars and OptionsParser are the most readable).

### Rspec

Examples...

```ruby  
namespace :testing do

  # exclusion example 
  desc 'Backend CI tests (rake testing:backend)'
  RSpec::Core::RakeTask.new('backend') do |t|
     t.rspec_opts = ['-Ilib', '--format documentation', '--color']
     t.pattern = Dir.glob('spec/*').reject { |path| ['spec/system', 'spec/requests'].include?(path) }
  end

  # inclusion example
  desc 'Frontend CI tests (rake testing:frontend)'
  RSpec::Core::RakeTask.new('frontend') do |t|
     t.rspec_opts = ['-Ilib', '--format documentation', '--color']
     t.pattern = ['spec/{system,controllers,requests,views}/**/*.rb']
  end

end
```