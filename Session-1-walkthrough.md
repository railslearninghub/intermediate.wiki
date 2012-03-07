
# Session 1 - Walkthrough

## Introduction (slides 1-6)

Rails Intermediate course has the same amount of Sessions (8) as Basic one. Each session has independent subjects to advance in Rails application development.

## Rails Environments and Configuration (slides 7-10)

### Environments

Rails applications are preconfigured with three standard modes of operation:

* development
* test
* production

The modes, are execution environments which define such settings as:

* Database to use
* Whether to cache classes
* Where and what to log
* etc.

The Rails environment can be defined with environment variables _RAILS_ENV_ or _RACK_ENV_. As a last resort Rails will default to **development** mode. Since, environment settings are configured in one file, as we will see later, it is very easy to add new environment to Rails application, for example **staging**.

### Recap

* Rubygem is a package manager for the Ruby programming language
* Gem is a standard format for distributing Ruby programs and libraries
* Bundler manages application dependencies
* Gemfile, located at the root directory of your project, is a Ruby based manifest file with specification of application dependencies

### Boot sequence

Whenever you start a process to handle requests with Rails (such as rails server, rails runner, rails console), the following files are involved in setting up the entire Rails stack:

* `config/boot.rb` - sets up Bundler and load paths. The file will `require 'rubygems'` and try to locate _Gemfile_. After it finds _Gemfile_, it will require _Bundler_ and call `Bundler.setup`, which adds dependencies of the application (including Rails itself), to make them available for the application to load.
* `config/application.rb` - Loads Rails gems, gems for the specified _Rails.env_ and configures application.
* `config/environment.rb` - Requires _application.rb_ and runs initializers. This file is the one started by _config.ru_ (rails server) and Passenger. 

By this moment, Rack and Rails is setup.

**Note:** All the changes to above files, require a server restart!

### config/application.rb

This is the place where all application wide configurations live. It also defines an application Module (name provided in Rails new) to allow running multiple Rails apps in the same process.

Some configurations in application.rb:

* `config.autoload_paths` - By default Rails loads the code in app folder. You can add other directories to the load path as we have seen with lib in Basic course.
* `config.active_record.observers` - Activates observers that should be always running. Observers (not covered in this course), are similar to callbacks but are written separately from models.
* `config.time_zone` - Timezone setting, default is UTC.
* `config.i18n.default_locale` - Application locale. All translations from _config/locales/*.rb,yml_ are auto loaded. Default is _:en_
* `config.filter_parameters` - Configures sensitive parameters which will be filtered from the log file.
* `config.generators` - Allows you to configure other generators to use with `rails generate` command, other than default ones (erb, fixtures, etc.)

### config/initializers

* Files in _config/initializers_ folder are loaded automatically on startup
* Enable you to break out configuration settings into smaller Ruby files
* The place where you will put your own initializers. For example, loading Application settings from YAML file.

Some initializers provided by default:

* `backtrace_silencer.rb` - Lets you modify the way that backtraces are shortened
* `secret_token.rb` - Contains a secret key, randomly generated with your app, which is used to sign cookies
* `mime_types.rb` - Adds additional mime types to use in `respond_to` blocks
* `session_store.rb` - Configures where to store sessions: _cookie_store_ or _active_record_store_ (database). For example, storing sensitive data in database sessions.
* `inflections.rb` - Custom inflection rules to help Rails transform the strings (singular, plural, etc.), in addition to _ActiveSupports Inflector class_.

### config/environments

Application wide settings can be overridden or customized in environments. These are three files stored in _config/environments_. Some of the settings are:

* `config.cache_classes` - Whether to cache classes or not. In development mode the value is false and it enables you to see changes immediately when browser is refreshed. Internally, when setting is true, Rails will use Ruby's require statement to load classes, and when it is false, it will use load instead.
* `config.whiny_nils` - Log error messages when accidentally call methods on nil.
* `config.consider_all_requests_local` - Shows full error messages.
* `config.action_controller.perform_caching` - Whether to perform caching.
* `config.action_mailer.raise_delivery_errors` - Whether to raise errors on mail delivery. In Development it is set to false, and you are still able to see mails in the console.
* `config.assets.compress` - Whether to compress assets.
* `config.log_level` - Log level, _:debug_, _:info_, etc. Useful when debugging the production environment.
* `config.logger` - Use different logger, for example Syslog
* `config.cache_store` - Cache store: file, memcached, etc. We will see them in Caching session.
* `config.action_controller.asset_host` - Enable serving assets from an asset server. All asset paths will be automatically prefixed with this hostname.
* `config.active_record.mass_assignment_sanitizer` - New in Rails 3.2. Raise exception on mass assignment protection. We will see it in Security session.


### References

* http://guides.rubyonrails.org/initialization.html
* http://guides.rubyonrails.org/configuring.html


## Testing techniques (slides 11-12)

### Factories

Rails fixtures could be replaced with factories. Why should I care? Fixtures are external dependencies which make tests brittle:

* Fixtures are often test specific
* Fixtures are hard to maintain, especially relationships
* Fixtures leave data around in database, they do not teardown

Let's use [[factory_girl_rails|https://github.com/thoughtbot/factory_girl_rails]], which is a Gem to add support for factories in Rails applications.

Add the gem into _:test_ group to _Gemfile_ and Run `bundle install`:

    group :test do
      gem 'factory_girl_rails'
    end

In order to use factories as default in Rails generator, we will customize our custom generators in _config/application.rb_ seen earlier. Open the file and add the following line:
    
    config.generators do |g|
      g.test_framework  :test_unit, :fixture_replacement => :factory_girl
    end
    
Now when we use Rails Model generator it will use factories instead of fixtures. Let's verify it:

    rails g model TestModel test:string
    rails destroy model TestModel test:string
   
#### Defining factories

Factories can be defined in several places:

* _test/factories.rb_ (Test::Unit) 
* _spec/factories.rb_ (RSpec)
* Files under _test/factories_
* Or for RSpec files under _spec/factories_

So, lets create our first Book factory. Create a file _test/factories/books.rb_ with the following code:

    Factory.define :book do |f|
      f.sequence(:title) { |n| "my_title_#{n}" }
      f.authors 'Efi Code'
      f.isbn '978-0-9776-1663-3'
      f.description 'Book description'
    end

The above code is straightforward, except the sequence. Factory sequence allows you to generate unique values.

When we have defined a factory, we can start using it in our tests. Open _test/units/book_test.rb_ and update the setup block as follows:

    setup do
      @book = Factory(:book)
    end
    
    rake test:units (should still pass)
    
The above line will create a record in the database. It is the same as using `Factory.create(:book)`. The power of factories is you can create a factory on the fly, hence not relying on separate files (fixtures). For example, we can set a title:

    @book = Factory(:book, title: 'My title')

It is just a Hash that will be passed to the factory. So we can have more values:

    @book = Factory(:book, title: 'My title', authors: 'My authors')
   
Or, we can even get the attributes of the factory:

    @book_attrs = Factory.attributes_for(:book, title: 'New title')


#### Refactoring Book tests

Now we can refactor _test/functional/books_controller_test.rb_. Open the file and follow these steps:

Add the setup block

    setup do
      @book = Factory(:book)
      @search_book = Factory(:book, title: 'Rails Recipes', isbn: '978-1-93435-677-7', authors: 'Chad Fowler')
    end

Replace `books(:steppenwolf)` with `@book` except the Search test cases.

Replace `books(:FIXTURE_NAME)` with `@search_book` in the Search test cases.

`rake test` should still pass.


#### Exercise 1: Refactoring Reservation tests

Add a reservation factory to _test/factories/reservations.rb_. `f.association` creates _belongs_to_ association and book record automatically.
    
    Factory.define :reservation do |f|
      f.association :book
      f.state 'free'
      f.email 'library@eficode.com'
    end
    
Update setup block in _test/units/reservation_test.rb_ to use Factory:

    setup do
      @new_reservation = Factory.build(:reservation)
    end
    
Replace `reservations(:reserved)` fixture in _test/units/reservation_test.rb_ to use Factory:

    reservation = Factory(:reservation, state: 'reserved')
   
Update setup block in _test/functionals/reservations_controller_test.rb_ to use Factories. You can use `Factory.build` to create new object.
    
    setup do
      @book          = Factory(:book)
      @reserved_book = Factory(:book)
      @reservation   = Factory(:reservation, book: @reserved_book, state: 'reserved')
    end
    
`rake test` should still pass.


#### Removing fixtures

Finally we can get rid of fixtures. In _test/test_helper.rb_ comment out fixtures:

    # fixtures :all
    
Remove _test/fixtures_ folder.


### Guard

Guard is CLI to easily handle events on file system modifications. There are many guards available, https://github.com/guard/guard/wiki/List-of-available-Guards

We will use guard-test to automatically run tests whenever we modify files. 

* Add guard-test to test group in Gemfile
* Run bundle install
* Initialize guard with `bundle exec guard init test`
* Start guard and modify some sources to see it in action `bundle exec guard`
    
### Shoulda


Shoulda is a Ruby Gem for writing powerful tests in Rails apps with very little code. It provides predefined "matchers", which we can use. For instance:

    should validate_presence_of :title
    should validate_uniqueness_of :title
    should respond_with :success
    should belong_to :user
   
More available here: http://rubydoc.info/github/thoughtbot/shoulda-matchers/master/frames.

* Add shoulda to _test group_ in _Gemfile_
* Run `bundle install`

Lets first refactor _test/unit/book_test.rb+ to use shoulda matchers. We will see how much we can reduce the code (follow the comments):

    # With context you can group a set of tests. You can even nest them. 
    # It provides a better test output and allows you to have context specific setup blocks.
    context 'book instance' do
      setup do
        @book = Factory(:book)
      end

      # test "name" block - can be rewritten with shoulda syntax
      should "have valid book" do
        assert @book.valid?
      end
    
      # we can test associations with this line
      should have_many(:reservations)

      # validation presence and uniqueness tests can be all replaced by these three lines
      should validate_presence_of   :title
      should validate_uniqueness_of :title
      should validate_presence_of   :authors
    
      # we have to use custom message here as our IsbnValidator does not use Rails default: "can't be blank"
      should validate_presence_of(:isbn).with_message(/is not a valid ISBN/)
      
      # we can also test values that should not be allowed
      should_not allow_value("dfjlaksfjds").for(:isbn)
    end

### Exercise 2: Refactoring Reservation tests to use Shoulda

    setup do
      @new_reservation = Factory.build(:reservation)
    end

    should validate_presence_of(:book_id)
    should validate_presence_of(:email)
    should allow_value("free").for(:state)
    should allow_value("reserved").for(:state)
    should_not allow_value("invalid@e").for(:email)

    should "not allow reservation if the book already reserved" do
      reservation = Factory(:reservation, state: 'reserved')
      copy = Reservation.new(reservation.attributes)
      assert !copy.save
      assert_match /book has been already reserved/, copy.errors[:book_id].join
    end

    # We need a separate context here as the tests below must run on created record
    context 'reservation record' do
      setup do
        @new_reservation.save
      end
  
      # Subject makes should to run matcher against this object and not the new one
      subject { @new_reservation }
  
      should_not allow_value("invalid").for(:state)

      should "be initially reserved" do
        assert_equal 'reserved', @new_reservation.state
      end
    end


### Mocks and Stubs (slide 13-14)

Wikipedia: Mocking is a technique in OOP to simulate objects that mimic the behavior of real objects in controlled way.

Why mocking?

* Mock non-deterministic results (e.g. the current time or the current temperature)
* Mock states that are difficult to create or reproduce (e.g. a network error)
* Mock slow operations
* Mock code that does not yet exist or may change behavior
* Mock information and methods exclusively for testing purposes


Mocks are not stubs:

Stubs are simply fake objects that make sure tests run smoothly. Mocks are smarter stubs, which verify the tests pass through them.
For example, stubs do not care if the method was called, mocks do. So, stubs just provide canned answers to calls made during the test.

We will see mocks and stubs implementation in later sessions.


References:

* [[Helpful links for Factories|https://github.com/thoughtbot/factory_girl/wiki/Helpful-Links]]
* [[What is Mocking?|http://en.wikipedia.org/wiki/Mock_object]]
* [[Mocks arent Stubs|http://martinfowler.com/articles/mocksArentStubs.html]]
* [[Railscast on Guard|http://railscasts.com/episodes/264-guard]]
* [[Guard Github page|https://github.com/guard/guard]]
* [[List of available Guards|https://github.com/guard/guard/wiki/List-of-available-Guards]]
* [[Shoulda documentation|http://rubydoc.info/github/thoughtbot/shoulda-matchers/master/frames]]



## Gems and plugins (slides 15-19)

We developers, tend to always look for ways to reapply existing solutions to the problems we encounter without reinventing the wheel. Sometimes, you find that standard Ruby or Rails APIs do not provide the features you need. Thats' where plugins and gems come into play. You can package your extension or even modification to Rails framework and distribute your program as a Gem or Plugin. Even though, Rails has the plugin system since 1.0, lately it became common to publish plugins as Gems.

Before creating our Gem, lets list the ways to find, assess and use the Gems. With over **35K** of Gems at http://rubygems.org, there is a big chance that the piece of functionality you are looking for has been already implemented.

### Finding Gems

When looking for a Gem for your application, we should analyze:

* Is the Gem still actively developed?
* Does it have good documentation?
* How often the new releases are published?
* How well it is tested?
* Does it have any bugs or issues that might relate to your functionality?
* What other people are saying about it?

Follow these resources to find answers to the above questions:

* http://ruby-toolbox.com - A web site that categorizes Gems and provides popularity metrics based on the number of downloads. It also shows some important information, such as Development activity, Links to documentation and Bug tracker, Comments, and Gem dependencies. 
* http://www.railsplugins.org - A web site, which tells whether a certain plugin compatible with Rails or Ruby version you are using. 
* http://github.com - Most of the Gems sources are nowadays hosted at Github. By going through the Github pages of the project, you can find such information as outstanding issues and bugs, documentation, commit activity, tags and branches, contributors, etc. Moreover, with the recent integration to Travis-ci, Github pages can show the Build status from Continuous Integration. By following the status link, you can find out the test coverage of the project and the test status. For example: http://travis-ci.org/#!/travis-ci/travis-ci
* http://rubygems.org - Finally, when you know the Gem you are looking for, go to Rubygems website and check compatibility and dependency data. Rubygems has also links to Documentation, Source code, etc.

### Specifying Gems

When you specify your dependencies in the _Gemfile_, take these into account:

* Always run bundle install after you updated _Gemfile_
* Check in _Gemfile.lock_ into version control system
* If your application heavily relies on certain Gem, for example Rails, lock the version explicitly: `gem 'rails', '3.2.2'`
* If you think your application will work with minor version upgrades, use this notation: `gem 'coffee-rails', '~> 3.1.1'`
* If you know your application does not work with certain version, use the `>, <, >=, <=` notation: `gem 'pg', '>= 0.11.0'`
* Otherwise, you can leave the version out

### Creating own Gem

We will extract _IsbnValidator_ to the Gem and publish it to Github. There is a Gem called [[Jeweler|https://github.com/technicalpickles/jeweler]], which is a library for managing and releasing RubyGem projects. It is like a scaffold generator for starting new RubyGem project.

We first need to install it:

    gem install jeweler --no-ri --no-rdoc
    
Now we need to generate Gem stubs by providing our intended Gem name to jeweler:

    jeweler isbn_validator
    
Several files and directories are created:

* `Rakefile` - setup for jeweler, running tests, generating documentation, and releasing to rubygems.org
* `README.rdoc` - with contribution guidelines and copyright info crediting you
* `LICENSE` - with the MIT licensed crediting you
* `Gemfile` - with development dependencies filled in
* `lib/isbn_validator.rb` - waiting for you to code
* `test/` - containing shoulda test suite

Lets now update a _Gemfile_ and specify the Gems we require. We will remove _rcov_ as we do not need it and add our dependency for ActiveModel. The _Gemfile_ should look like this:

    source "http://rubygems.org"

    gem "activemodel", ">= 3.0"

    group :development do
      gem "shoulda", ">= 0"
      gem "rdoc", "~> 3.12"
      gem "bundler", "~> 1.0.0"
      gem "jeweler", "~> 1.8.3"
    end


Then, we need to add Gem information and dependencies. Open the _Rakefile_ and update the following fields:

    gem.summary = %Q{Dead simple Isbn Validator with ActiveModel support}
    gem.description = %Q{Dead simple Isbn Validator with ActiveModel support extraced from Eficode Academy: Rails Intermediate Course}
    gem.email = "YOUR EMAIL"
    gem.authors = ["Author 1", "Author 2"]
    gem.add_dependency 'activemodel', '>= 3.0'

Also, remove everything related to _rcov_ from the _Rakefile_.

Now add the implementation from our course code base in _lib/isbn_validator.rb_ to the created Gem under _lib_. Put the following line in the top of the file:

    require 'active_model'
   
Finally, add the the tests from our course code base in _test/isbn_validator.rb_ to the created Gem under test. Do not add the class definition, nor require test_helper line. Also, replace test methods with should to use shoulda.

We can now verify whether our tests still pass:

    bundle install
    rake test
   
In order to publish our Gem to Github we need to perform the following steps:

* Update README.rdoc with description of this Gem
* Set the version of this Gem: `rake version:write MAJOR=0 MINOR=1 PATCH=0`
* Generate and validate gemspec: `rake gemspec`
* Commit our changes
* Publish to Github with the Rake task: `rake git:release`
    
**Note:** `rake release will` publish to http://rubygems.org instead.

That's it. We have published our Gem to Github and can use it in our application. Let's see how:

Add our published Gem to the Gemfile. Notice, how we use Git URL to the Gem. Bundler supports it!
   
    gem 'isbn_validator', :git => 'git@github.com:Eficode/isbn_validator.git'
    bundle install

* Remove IsbnValidator implementation from our code base: test/unit/isbn_validator_test.rb and lib/isbn_validator.rb
* Run the tests
* If all tests pass, commit your code!


References:

* [[Gem Versioning and Bundler: Doing it Right|http://yehudakatz.com/2011/05/30/gem-versioning-and-bundler-doing-it-right]]
* [[Using >= Considered Harmful (or, What’s Wrong With >=)|http://yehudakatz.com/2010/08/21/using-considered-harmful-or-whats-wrong-with]]
* [[Rdoc Documentation|http://rdoc.rubyforge.org/RDoc.html]]
