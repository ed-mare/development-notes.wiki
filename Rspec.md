* [Rspec](https://relishapp.com/rspec/)
* [Rspec matchers](https://www.rubydoc.info/github/rspec/rspec-expectations/RSpec/Matchers)
* [Equality Matchers](https://relishapp.com/rspec/rspec-expectations/v/3-8/docs/built-in-matchers/equality-matchers)
* [Spies](https://relishapp.com/rspec/rspec-mocks/docs/basics/spies)

```ruby 
# equality
expect(a).to equal(b) # passes if a.equal?(b)
expect(a).to eql(b)   # passes if a.eql?(b)
expect(a).to be == b  # passes if a == b
expect(a).to eq(b)    # passes if a == b

# is subclass 
expect(x.class).to be < ParentClass

# responds to 
expect(x).to respond_to(:timed_out?)

# between 
expect(a_time).to be_between(now, now + 3.seconds)
expect(10).not_to be_between(1, 10).exclusive

# error 
expect { raise StandardError, "my message" }.to raise_error.with_message(/my mess/)

# SPIES 

# logs something
expect(logger).to receive(:info).with(/foobar/)
some_action_that_logs_here()
```