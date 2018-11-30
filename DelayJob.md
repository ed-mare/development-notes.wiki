##  Articles 

* [Salsify: Delayed Job Callbacks and Hooks](https://www.salsify.com/blog/engineering/delayed-jobs-callbacks-and-hooks-in-rails)

## Order of Execution

### DelayJob

The order of callback calls for a **successful** job execution is:

* before
* perform (to do the real work of the job)
* success
* after

The order of callback calls for a **failed** job execution is:

* before
* perform (to do the real work of the job)
* error
* after
* failure

### ActiveJob

ActiveJob callbacks are: 

* before_enqueue
* after_enqueue
* around_enqueue
* before_perform
* after_perform
* around_perform

### DelayJob callbacks != ActiveJob callbacks

As of Rails 5.2.1 and DelayJob (4.1.3 active record), **after_perform** DOES NOT execute when an exception is thrown. DelayJob's **after** callback is superior because it's always called.