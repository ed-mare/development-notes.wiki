* [Rspec](https://relishapp.com/rspec/)
* [Rspec matchers](https://www.rubydoc.info/github/rspec/rspec-expectations/RSpec/Matchers)
* [Equality Matchers](https://relishapp.com/rspec/rspec-expectations/v/3-8/docs/built-in-matchers/equality-matchers)
* [Spies](https://relishapp.com/rspec/rspec-mocks/docs/basics/spies)

* [Comprehensive Examples!!!](https://github.com/eliotsykes/rspec-rails-examples)

## Matchers

```ruby 
# equality
expect(a).to equal(b) # passes if a.equal?(b)
expect(a).to eql(b)   # passes if a.eql?(b)
expect(a).to be == b  # passes if a == b
expect(a).to eq(b)    # passes if a == b

# is subclass 
expect(x.class).to be < ParentClass

# is instance of 
expect(o).to be_an_instance_of(MyClass)

# responds to 
expect(x).to respond_to(:timed_out?)

# between 
expect(a_time).to be_between(now, now + 3.seconds)
expect(10).not_to be_between(1, 10).exclusive
expect(actual).to be_within(delta).of(expected)

# matchers and operators
expect(actual).to be >  expected
expect(actual).to be >= expected
expect(actual).to be <= expected
expect(actual).to be < expected
expect(actual).to match(/expression/)
expect("a string").to include("str")
expect(actual).to start_with expected
expect(actual).to end_with expected

# error 
expect { raise StandardError, "my message" }.to raise_error.with_message(/my mess/)
expect { raise StandardError, "my message" }.to raise_error(StandardError)

# change
expect { SomeJob.perform_later(user.id) }.to change(Delayed::Job, :count).by(1)

# SPIES 

# logs something
expect(Rails.logger).to receive(:info).ordered  # optional, if called more than 1x
expect(Rails.logger).to receive(:info).with(/foobar/)
some_action_that_logs_here()

# See also
# https://stackoverflow.com/questions/10998160/rspec-how-to-test-rails-logger-message-expectations
# http://www.relishapp.com/rspec/rspec-mocks/v/3-4/docs/setting-constraints/matching-arguments

# ASSOCIATION LOAD
expect(record.association(:name).loaded?).to eq(false) 

```

## Support 

```ruby 
# file - rails_helper.rb

require 'spec_helper'
require 'shoulda/matchers'
require 'database_cleaner'

ENV['RAILS_ENV'] ||= 'test'
require File.expand_path('../../config/environment', __FILE__)
require 'rspec/rails'

# Add spec helpers, matchers, shared_contexts, shared_examples in spec/support dir
Dir[Rails.root.join('spec/support/**/*.rb')].each { |f| require f }

RSpec.configure do |config|
   ...
   # include helpers used in most tests here
   config.include FactoryBot::Syntax::Methods
   config.include Helpers::EnvVariables
   ...
end 

# https://github.com/thoughtbot/shoulda-matchers
Shoulda::Matchers.configure do |config|
 config.integrate do |with|
   with.test_framework :rspec
   with.library :rails
 end
end
```

### Shared Context [(Docs)](https://relishapp.com/rspec/rspec-core/docs/example-groups/shared-context)

```ruby 
# spec/support/shared_context/foo_examples.rb
RSpec.shared_context 'foo examples' do

  let(:foo) { 1 }
  let(:bar) { 2 }

   def foobar 
     return 'baz'
   end 

end 


# spec/foo_spec.rb
require 'rails_helper'
RSpec.describe Foo do

  include_context 'foo examples'

  describe '.something' do 
     it 'returns a number' do 
       expect(Foo.something).to eq(bar)
     end 
  end

end  
```

If methods are for a limited context like for a specific test or spec, they can be defined inline in the appropriate scope:

```ruby 
describe '#foo' do 

  # scoped to #foo tests.
  def verify_conditions(object)
     expect(object.x).to eq(1)
     expect(object.y).to eq(2)
  end

  it 'does something' do 
     obj = MyClass.new
     verify_conditions(obj)
     expect(obj.foo).to eq(3)
  end 

end 
```

### Shared Example [(Docs)](https://relishapp.com/rspec/rspec-core/v/3-8/docs/example-groups/shared-examples)

```ruby 

# spec/support/shared_examples/has_title.rb
shared_examples_for 'HasTitle' do |factory_type, expected_title_attr|
  let(:factory_type) { factory_type }

  describe '.has_title' do 
    it 'assigns something' do 
       record = build(factory_type)
       expect(record.class.title_attribute).to eq(expected_title_attr)    
     end 
  end 

  # ... 
end 

# spec/mymodel.rb 
require 'rails_helper'
RSpec.describe MyModel, type: :model do
  # ...
  it_behaves_like 'HasTitle', :my_model, :title
  # ...
end 
```

## Stubbing 

### Creating Test Classes 

[Good article here.](https://makandracards.com/makandra/47189-rspec-how-to-define-classes-for-specs)

This puts the class in the global namespace which can cause collisions: 

```ruby 
describe Notifier do
  class TestRecord
    # ...
  end
  
  let(:record) { TestRecord.new }
  
  it { ... }
end
``` 

Instead define classes in a module and, optionally, use rspec stub_const:

```ruby
module XyzPolicyTest
  class Class1
    ...  
   end 
end 

RSpec.describe XyzPolicy, type: :model do
  before do 
     stub_const("Class1", XyzPolicyTest::Class1)
  end 
  it 'does something' do 
    expect(Class1.new(1,2,3)).to change(...)
  end 
end 
```

Or define it in a **let**:

```ruby 
describe Notifier do
  let(:test_class) do
    class Foo 
      include Bar 
      ...
    end

    Foo
  end
end

  it do
   expect(test_class.new).to be_a(...)
  end
end
```

### Create Test Controller (Anonymous) 

Example testing a controller mixin:

```ruby 
RSpec.describe PagingController, type: :controller do

  # use anonymous controller
  controller(ActionController::Base) do
    include PagingController
    def fake_index
      render body:'raw text'
    end
  end

  before do
    routes.draw { get 'fake_index' => 'anonymous#fake_index' }
  end

  describe '#page' do
    it 'sets @page to params[:page]' do
      get :fake_index, :params => { page: '23' }
      expect(response.body).to eq 'raw text'
      expect(controller.send(:page)).to eq 23
    end
  end
end 
```

### Typhoeus 

[Typhoeus Stubbing (bottom of page)](https://github.com/typhoeus/typhoeus)

```ruby 
# *** Be sure to add the following
before(:each) { Typhoeus::Expectation.clear }

response = Typhoeus::Response.new(code: 200, body: "{'name' : 'paul'}")
Typhoeus.stub(/example/).and_return(response)
Typhoeus.get("www.example.com") == response #=> true

# You may also specify an array for the stub to return sequentially.

Typhoeus.stub('www.example.com').and_return([response1, response2])
Typhoeus.get('www.example.com') == response1 #=> true
Typhoeus.get('www.example.com') == response2 #=> true
```

## Database Cleaner 

* [Rspec, factorybot, database cleaner with threads issues](https://stackoverflow.com/questions/42544541/database-empty-in-new-thread-process-testing-with-rspec-factory-girl)

```ruby
# rails_helper.rb 
config.before(:suite) do
    DatabaseCleaner.strategy = :transaction
    DatabaseCleaner.clean_with(:truncation)
  end

  config.around(:each) do |example|
    if example.metadata[:bypass_cleaner]
      example.run
    else
      DatabaseCleaner.cleaning do
        example.run
      end
    end
  end

# skip database cleaner for tests that may have issues 
# with it (i.e., threads).

it 'uses optimistic locking', bypass_cleaner: true do
  DatabaseCleaner.clean
   blog = create(:blog)

   threads = []
   for i in 1..5 do
     threads.push(
       Thread.new(i, blog) do |i, blog|
         ActiveRecord::Base.connection_pool.with_connection {
           blog.vote(i.even?)
         }
       end
      )
   end
   threads.each {|t| t.join }
    
   # assertions here
end 

```

## Examples

### Mailer

```ruby 
RSpec.describe MyMailer, type: :mailer do

  # REMEMBER:
  # type: :mailer clears out deliveries for you so there is no 
  # need for ActionMailer::Base.deliveries.clear or 
  # ActionMailer::Base.deliveries = [] on before/after hooks.

  describe "something" do
    let(:user) { create(:user) }
    let(:mail) { MyMailer.something(user.id) }

    it "renders the headers" do
      expect(mail.subject).to eq("The expected subject here")
      expect(mail.to).to eq([user.email])
      expect(mail.from).to eq([mycompany@foo.com])
    end

    it "renders the body" do
      expect(mail.body.encoded).to match("Hello #{user.first_name}")
      expect(mail.body.encoded).to match(/This is a mailer sent to you/)
    end
  end
end 
```

## Rake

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