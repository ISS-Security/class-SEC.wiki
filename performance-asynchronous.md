# Asynchronous coding (in Ruby)

## Multi-threading
  - [Ruby Concurrency and Parallelism: A Practical Primer](http://www.toptal.com/ruby/ruby-concurrency-and-parallelism-a-practical-primer)
    - Multiprocessing
    - Multithreading: CRuby vs. JRuby
    - Thread pooling: plain ruby vs. Celluloid gem
    - Background jobs: Sidekiq/Redis vs.
  - [Threads in Ruby](http://www.sitepoint.com/threads-ruby/)
  - [Ruby Threads and Processes](http://phrogz.net/programmingruby/tut_threads.html)
    - Creating Ruby Threads
    - Threads and Exceptions
    - Mutual Exclusion (Mutex)

- Concurrent Patterns
  - [`concurrent-ruby` gem](http://ruby-concurrency.github.io/concurrent-ruby/file.thread_pools.html)

## Workers
- [Sidekiq](http://sidekiq.org)
  - Using Sidekiq
    - [Free background jobs on heroku](https://coderwall.com/p/fprnhg/free-background-jobs-on-heroku)
    - [Sidekiq Example](https://github.com/mperham/sidekiq/blob/master/examples/sinkiq.rb)
    - [Comparing Background Processing Libraries: Sidekiq](http://www.sitepoint.com/comparing-background-processing-libraries-sidekiq/)
    - [Sidekiq with Redis](https://github.com/mperham/sidekiq/wiki/Getting-Started)
    - [Running Sidekiq concurrently on a single worker with Heroku](http://blog.mattheworiordan.com/post/44862390383/running-sidekiq-concurrently-on-a-single-worker)
  - Extras
    - [How to Implement a Progress Bar Using Sidekiq Status](http://www.sunwooyang.com/posts/3)
- Resque
  - [Heroku Cedar Background Jobs for free!](http://nofail.de/2011/07/heroku-cedar-background-jobs-for-free/)
- [Ruby + Elixir](http://www.neo.com/2014/08/11/ruby-elixir-polyglottin-ftw)
