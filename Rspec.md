* [Rspec](https://relishapp.com/rspec/)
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

# error 
expect { raise StandardError, "my message" }.to raise_error.with_message(/my mess/)

# SPIES 

# logs something
expect(logger).to receive(:info).with(/foobar/)
some_action_that_logs_here()
```