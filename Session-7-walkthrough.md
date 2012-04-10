## Performance Intro

Performance is an integral part of any Web application. We have to ensure a pleasant browsing experience, by allowing users not to wait too long before the page is completely loaded.

Even though there have been concerns of Rails scalability, many high-traffic sites such as Twitter, Groupon, Github, etc., have proven Rails scales just like any other Web application. Nowadays, you can make your Rails app very responsive and scalable with ease. During this session we will learn common practices to squeeze the maximum performance out of your Rails apps.

### How to improve performance?

As any other Web development framework, Rails consists of various parts that all affect the performance of an application. Therefore, when optimizing a Rails application, developer should know how to:

* Analyze and measure the performance
* Implement Caching
* Write efficient Ruby code
* Use proper Ruby libraries
* Optimize Web server
* Optimize Database

### Terms

When talking about Performance, developers often tend to interchangeably use the terms Benchmarking and Profiling. However, these are different concepts:

* Benchmarking - Creating a set of performance results for a given set of tests. The tests represent the performance of an entire application or parts of it.
* Profile - Diagnosing the performance bottlenecks. While benchmark tests are the theoretical limits of an application, profilers show you a snapshot of what is actually occurring on your system.


### Analyze and measure

To understand what to optimize we need to benchmark and profile our Rails application. There are a number of tools available:

* [New Relic](http://newrelic.com/) - commercial tool for monitoring and analyzing performance.
* [rack-bug](https://github.com/brynary/rack-bug) - Rails middleware which enables a diagnostic toolbar in a browser (database queries, template rendering, etc.) .
* [ScoutApp](https://scoutapp.com/) - Another commercial tool for monitoring and performance analysis. Includes various plugins contributed by the users (disk usage, server load, etc.)
* [Yslow](http://developer.yahoo.com/yslow/) - Analyzes web pages and suggests ways to improve the performance.
* [Google Chrome Developer Tools](http://code.google.com/chrome/devtools/) - An integrated environment for debugging, optimizing, and understanding a web application, or website, running in Google Chrome.

Generic tools:

* [HP httperf](http://www.hpl.hp.com/research/linux/httperf/) - Extremely robust tool for measuring web server performance of any HTTP based Web application.
* [ab](http://httpd.apache.org/docs/2.2/programs/ab.html) - Apache HTTP server benchmarking tool.


Command line tools:

* [Ruby Perf Tools](https://github.com/tmm1/perftools.rb) - Ruby tool based on Googles' [gperftools](http://code.google.com/p/gperftools/) allows to profile application in terms of CPU and Memory usage.
* [rake test:benchmark](http://guides.rubyonrails.org/performance_testing.html#benchmarker) - Rails provided Rake task to gather metrics about each test run.
* [rake test:profile](http://guides.rubyonrails.org/performance_testing.html#profiler) - Rails provided Rake task to analyze your tests using external profiler.


### How to improve performance?

In order improve performance we need to:

1. Create a baseline - Enables us to compare our optimizations and find out % of performance boost after a certain optimization.
2. Profile to find bottlenecks - Run a number of profiler tools to find bottlenecks.
3. Remove bottlenecks - Reengineer the code base to remove the bottlenecks.
4. Repeat - Repeat above steps until we are satisfied.



### Creating a baseline

To create a baseline we need to generate some test data. Once we import our test data of books, we will run our application on local machine in Production mode and also on Heroku. We will then take a note of the performance results and continue to "profiling" and "removing bottlenecks" steps.

At the moment our application deployment to Heroku does not work, because we have added Application wide settings file (`settings.yml`) in the previous session and Heroku server is not aware of it. Heroku supports [config variables](https://devcenter.heroku.com/articles/config-vars) which we can use. The configuration variables in Heroku are environment variables that can be read by our production application. Hence, we will create a Rake task, which reads our `settings.yml` file and sends variables to Heroku using `heroku config:add` command. Create a file under `lib/tasks/heroku.rake` with the following code:


    namespace :heroku do
      desc "Send application settings to Heroku"
      task :config do
        puts "Reading config/settings.yml and sending config vars to Heroku..."
        CONFIG = YAML.load_file('config/settings.yml')['production'] rescue {}
        command = "heroku config:add"
        CONFIG.each {|key, val| command << " '#{key}=#{val}' " if val }
        system command
      end
    end


In the code above, we are creating a rake task under `heroku` namespace. We also define the task description (`desc`) and name (`config`). Rake namespaces allow us not to conflict with Rails or other Gems provided tasks. The code simply reads the YAML file (must exist beforehand) and sends heroku command to add a variable on the server. We can now run this Rake task:

    # If you haven't created a Heroku instance yet
    heroku create --stack cedar
    
    rake heroku:config

Then we will create another Rake task to generate books. Create a file `lib/tasks/app.rake`:

    namespace :app do
      desc 'Generate given number of books'
      task :generate_books, [:num_of_books] => :environment do |t, args|
        raise "Count is not provided" if args.num_of_books.to_i == 0
    
        1.upto(args.num_of_books.to_i) do |i|
          Book.create(
            title: "Generated book #{i}",
            authors: "Efi Code",
            isbn: "978-0-9776-1663-3",
            description: "Lorem ipsum dolor sit amet, consectetur 
                          adipisicing elit, sed do eiusmod tempor incididunt ut 
                          labore et dolore magna aliqua. Ut enim ad minim veniam, 
                          quis nostrud exercitation ullamco laboris nisi ut aliquip 
                          ex ea commodo consequat. Duis aute irure dolor in reprehenderit in 
                          voluptate velit esse cillum dolore eu fugiat nulla pariatur. 
                          Excepteur sint occaecat cupidatat non proident, sunt in culpa 
                          qui officia deserunt mollit anim id est laborum."
          )
        end
    
      end
    end
    
We are using Rake parameter `num_of_books` to allow generating any number of books we need. Run the rake task locally for development, production and Heroku targets:

    # Comit and deploy to heroku
    git add lib/tasks
    git commit -m 'Add application rake tasks'
    git push heroku master
    
    # Run migrations
    heroku run rake db:migrate

    rake app:generate_books[100]
    RAILS_ENV=production rake db:migrate
    RAILS_ENV=production rake app:generate_books[100]
    heroku run rake app:generate_books[100]


Great, we have the test data and ready to profile our application to find any bottlenecks.


### Profile to find bottlenecks

Page responsiveness is the amount of time it takes to load a Web page on a browser. We will measure and analyze page responsiveness using these tools: YSlow, Google Chrome Developer Tools and NewRelic. Page responsiveness can be improved by optimizing Browser Load Time and Server Performance. We will start with Browser Load Time.


#### YSlow

Install YSlow extension through Google Chrome or Firefox, start application in **development** mode and open YSlow, then click "Run Test". As you noticed, we got grade "C" with an overall performance score of 72. We are running in development mode and do not get the benefits of Rails production settings and Asset Pipeline.

We will do the same now, but in **production mode**:

    rails server -e production
    
Run YSlow, and you will see the power of Rails production mode. Our grade is "A" with an overall performance score of 95. There are some sections that require improvements outside of our application:

* Use a Content Delivery Network (CDN) - CDNs distribute static (images, css, and javascript) content all over the world, so that users are fetching them through the nearest possible server. Our application will not benefit much from CDNs, because most of our content is served from the Database. CDNs are good for such websites as Video and Image hosting. Some popular CDNs are [Amazon CloudFront](http://aws.amazon.com/cloudfront/), [Akamai](http://www.akamai.com/) and [CDNNetworks](http://www.cdnnetworks.com/). As we have seen in Session 1, we can easily configure `asset_host` in the `config/environments/production.rb` to point to CDN server.

* Compress components with Gzip - Compression reduces response times by reducing the size of the HTTP response. Gzip is a popular compression that can be easily enabled in a Web Server, such as [Apache](http://httpd.apache.org/docs/2.2/mod/mod_deflate.html) or [Nginx](http://wiki.nginx.org/HttpGzipModule). 

* Add expires headers in the Web server - Caches the static content to avoid unnecessary HTTP requests on subsequent page views. We do not have to worry about updating our assets and invalidating the cache, as Rails appends a fingerprint to an asset URL. You can verify it by viewing the source of our Books Logo image tag. 

    <img alt="Books" src="/assets/books-f5aa4dd17c02d95ea52cc6ad3cd64b2c.png" width="20px">
    

On the server side we can use the following Apache or Nginx configurations:

    # Nginx configuration
    # Add expires header for static content
    location ~* \.(jpg|gif|png|css|js)$ {
      if ( -f $request_filename) {
        expires max;
        break;
      }
    }
    
    # Apache configuration
    <ifmodule mod_expires.c>
      <filesmatch "\.(jpg|gif|png|css|js)$">
        ExpiresActive on
        ExpiresDefault "access plus 1 year"
      </filesmatch>
    </ifmodule>
    
If we open our Heroku instance, we should see that it already adds Gzip compression and our overall performance score is now 97!.



#### Google Chrome Developer Tools

According to the results above with YSlow tool, we did not have to do much to improve Browser Load Time. Rails provides us necessary defaults to make our pages load faster in Production mode.  We can now move to Server Performance improvements.

We will use Google Chrome Developer Tools to write down response times when running application on localhost and Heroku. Open Google Chrome, go to _View -> Developer -> Developer Tools_. Then in Developer Tools, click on the **Network** tab and refresh the browser. You should probably open two tabs in Incognito mode (_File -> New Incognito Window _) so that the session key does not conflict. The goal is to come up with some kind performance table:


    | Host      | Page        | # reqs | Wait time  | Total time |
    | Heroku    | Books#index | 4      | ~200ms     | ~550ms     |
    | Heroku    | Books#show  | 5      | ~170ms     | ~500ms     |
    | Localhost | Books#index | 4      | ~40ms      | ~140ms     |
    | Localhost | Books#show  | 5      | ~15ms      | ~100ms     |


#### NewRelic

NewRelic is a commercial tool to profile and monitor Web applications. You may sign up at [New Relic](http://newrelic.com/) site and follow instructions on how to configure it. Teachers repository already has the configuration file and the Gem. With all the tools mentioned above, NewRelic really excels in visualizing performance data gathered, so we do not need any manual work, as with Google Chrome Developer Tools. 

In order to add Support for New Relic in Heroku, we have to enable an add-on:

    heroku addons:add newrelic:standard
    
Surf through the Library pages at Heroku and look at these charts:

* BooksController#index -> Performance breakdown -> Response time
* BooksController#show  -> Performance breakdown -> Response time

As you might have noticed, the most time consuming operations are to Render the pages and run ActiveRecord queries. It slows down even more when we are looking at the `Books#show` page.

Now, when we have our measurement data gathered (baseline), we can go further optimizing our application.


### Remove bottlenecks - Caching

We can significantly speed up our application by utilizing Rails caching and avoid expensive round-trips to the database. We will look at three different caching techniques this session, which are provided by Rails framework:

* Page caching
* Action caching
* Fragment caching


#### Page caching

Page caching is a Rails mechanism, which allows the request for a generated page to by fulfilled by the Web server (Apache or Nginx), without ever having to go through the Rails stack.

We can enable caching by setting the value in `config/environments/*.rb`. Let's enable it temporarily for development so we can see how it works.

    # config/environments/development.rb
    
    config.action_controller.perform_caching = true
    
We will enable page caching for the Books#index page. Open `app/controllers/books_controller.rb` and add the following line at the top of the file:

    class BooksController < ApplicationController

      caches_page :index
      ...
    end
    
When you refreshed the page, you will notice this line in the Rails console:

    Write page /PATH_TO_YOUR_APP/rails-int/public/index.html (0.5ms)
    
If you refresh the page several times again, you will never see a hit to Rails application, meaning the SQL query to find all books is not executed, but the static page from cache is served. This is great, however try to create a new book and you will not see it in the list. Can you guess why? 

Yes, we have to invalidate the cache whenever we add a new book or update any information visible on the index page. Let's do it now:


    def create
      @book = Book.new(params[:book])
      if @book.save
        expire_page action: 'index'
        ...
    
    def update
      if @book.update_attributes(params[:book])
        expire_page action: 'index'
        ...
        
    def destroy
      @book.destroy
      expire_page action: 'index'
      ...

Whenever we create, update or destroy the book we are expiring the cache for the index action. Let's try it now:

* Remove the cached file in `public/index.html`
* You should now see the Book created previously
* Delete one book
* And look at the Rails console to verify that first the cache was "expired", then "missed" and then a new cache was "written":

    Expire page .../public/books.html (0.1ms)
    cache: [GET /books] miss
    Write page .../public/books.html (0.3ms)
    
We can also configure cache directory for development environment by adding this line to `config/environments/development.rb`:

    config.action_controller.page_cache_directory = Rails.root.join('public', 'cache')

Caching also works nice with `respond_to` blocks. If we would go now to `http://localhost:3000/books.xml`, we should see Rails will cache `public/cache/books.xml` page.

To wrap up, let us outline **When to use Page caching?**: When user sees exactly the same content on the page.


#### Sweepers

Adding cache expiration calls might get complicated when you have more complex application. Luckily, there is a cache sweeping mechanism, which allows you to get around having a ton of `expire_*` calls in your code. This is especially useful when we have to share expiration calls between various controllers. For example, if we would show a reservation status on the Books#index page, we would have to expire it in ReservationsController - not DRY.

Cache sweepers allow us to observe controllers and models, so that when data has changed, Rails automatically calls the expiration calls. We first need to configure the location of our sweepers:

Create a folder at `app/sweepers`. Then, remove all `expire_page action: 'index'` lines from BooksController and add `cache_sweeper` line:

    class BooksController < ApplicationController

      caches_page :index
      cache_sweeper :book_sweeper
      ...
      
Then, create the `app/sweepers/book_sweeper.rb` and restart the server:

    class BookSweeper < ActionController::Caching::Sweeper

      # This sweeper will keep an eye on the Book
      observe Book

      # After book is created, expire cache
      def after_create(book)
        expire_cache_for(book)
      end

      # After book is updated, expire cache
      def after_update(book)
        expire_cache_for(book)
      end

      # After book is deleted, expire cache
      def after_destroy(book)
        expire_cache_for(book)
      end

      private 

      def expire_cache_for(book)
        expire_page(controller: 'books', action: 'index')
      end

    end

Everything should work the same way, but now Rails automatically observes Book model and runs the cache expiration. You can use any ActiveRecord callbacks we have seen. This code is much cleaner and we can add cache expiration easily to other controllers by just defining the sweeper.


#### Action caching

One of the problems with Page Caching is that you cannot use it for pages that require to restrict access somehow. Action Caching works like Page Caching except for the fact that the incoming Web request does go from the Web Server to the Rails stack and Action Pack so that before filters can be run on it before the cache is served. This allows authentication and other restriction to be run while still serving the result of the output from a cached copy. Unfortunately, in our application we do not have a use for an Action Caching.

However, consider you have a Librarian accessing a different view than Books#index, which shows more information about the books, such as reservation status, etc. This is a good place to use an Action Caching, because we would need to run a `before_filter` to verify the current user has *Librarian/Admin* role. 

Action Caching is very similar to Page Caching, but instead you would use these methods:

    caches_action :index
    expire_action :action => :index
    
Another difference between Page and Action/Fragment Caching is that Page Caching is always stored on disk. Action Caching and Fragment caching are more advanced, so you can configure various cache storages:

* Memory store - Cache is stored in RAM. It is good until you run out of memory.
* File store - Cache is stored on disk.
* Memcache store - Cache is stored in [Memcached](http://memcached.org/) - free & open-source, distributed, high-performance memory object caching system.

To wrap up, let us outline **When to use Action caching?**: When you can't use Page caching, because some filter is executed on every view, but the resulting content remains the same.


#### Fragment caching

Life would be perfect if we could get away with caching the entire contents of a page or action and serving it out to the world. Unfortunately, dynamic web applications usually build pages with a variety of components not all of which have the same caching characteristics. In order to address such a dynamically created page where different parts of the page need to be cached and expired differently, Rails provides a mechanism called Fragment Caching. Fragment Caching allows a fragment of view logic to be wrapped in a cache block and served out of the cache store when the next request comes in.

In our application we could easily fragment cache Books#show page. As this page shows the variable information about reservation and tags, if we would go with Page caching, we would need to invalidate cache when tag is added/removed or when reservation is made. In addition, we would also need to invalidate cache when book is updated or removed. Can you imagine how much code we have to add?

With fragment caching we can use unique cache key and the Rails magic :) Let us see how:

Wrap the entire code in `app/views/books/show.html.haml` in:
   
    <% cache @book do %>
      ...
    <% end %>
    
We also won't need a `@book_reservation` object in the `BooksController#show` action, so remove it. Also in the `app/views/show.html.haml` replace `@book_reservation` with `@book.reservation`.

Open any book page, refresh two times and compare the logs in the console. In the first request, cache was missed, then **5 SQL queries** were executed, then fragment cache was written to the disc. In the consequent requests, only **2 SQL queries** were executed and much less renders of the partials! Rails magically creates us a unique cache keys from the `@book` object we passed to the `cache` method and appends a `updated_at` timestamp to it. We can see it in the Rails console:

    book = Book.first # find first book
    book.cache_key    # call the cache_key, which also used by the view file
    => "books/5-20120328113727"  # cache key with an ID and updated_at
    
    book.touch
    book.cache_key
    => "books/5-20120404193733"
    
    Rails.cache.class # cache store
     => ActiveSupport::Cache::FileStore    
    
With above commands we checked our cache store and saw that `touch` method on the ActiveRecord object updates a timestamp, hence providing us a new cache key. We can also change cache store location from `config/environments/development.rb`:

    config.action_controller.cache_store = :file_store, Rails.root.join('public', 'cache')
    
If you already tried an application, you have probably noticed the problems:

* When you reserve or free the book, we still get the cached version of the page
* When you add or remove a tag, we have the same problem

Since, our fragment cache key uses `updated_at` timestamp, it is very easy to fix it. Rails `belongs_to` association supports `touch`, which is exactly what we need - update Book model when associated models change. Update your `reservation.rb` and `tagging.rb` models:

    belongs_to :book, touch: true

Thats' it! Fragment caching in Rails is very useful and allows us not to worry about cache expiration. 

To wrap up, let us outline **When to use Fragment caching?**: When you can't use Page or Action caching and you need to cache individual components of the page.

#### Cache expiration sucks

_"There are only two hard things in Computer Science: cache invalidation and naming things" Phil Karlton_

Cache invalidation might be extremely complicated as sometimes you would need to expire hundreds of different places. Memcached, distributed caching system mentioned earlier, allows not to expired cache at all. Check out this great screencast on this topic: http://railslab.newrelic.com/2009/02/19/episode-8-memcached


### Aftermaths

It's interesting to see if caching and optimizations have improved the performance. Go through the Google Chrome Developer Tools and NewRelic section now, and you will find out there is about 40% performance boost!


References:

* [Heroku config variables](https://devcenter.heroku.com/articles/config-vars)
* [Profiling Ruby With Google's Perftools](http://www.igvita.com/2009/06/13/profiling-ruby-with-googles-perftools/)
* [Ruby on Rails Performance Testing Guide](http://guides.rubyonrails.org/performance_testing.html)
* [Great slideset about Rails performance](http://www.slideshare.net/ihower/rails-performance)
* [Screencast on Scaling Rails](http://railslab.newrelic.com/scaling-rails)
* [Ruby on Rails Guide on Caching](http://guides.rubyonrails.org/caching_with_rails.html)
* [Scaling Rails ScreenCast - Memcached](http://railslab.newrelic.com/2009/02/19/episode-8-memcached)
