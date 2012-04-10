# Eficode Academy - Ruby on Rails - Intermediate

[[http://eficode.com/images/logo.png]] 

**Welcome to Ruby on Rails Intermediate course provided by Eficode Academy!**

***

## About the course

## Course Chat

We also have a chatroom in [[Campfire|https://eficodeacademy.campfirenow.com/]] for the course. All the participants should have received a personal email invitation. If you haven't got an account and want one, contact your teacher.

## What if I missed the session or some code?

If you missed a session or simply want to get the latest code base go to [[Git Tags|https://github.com/Eficode/rails-int/tags]] of this project. Then click on the session ZIP you want to download. **Note**: Do not try get the future sessions as you will have problems following along in the class.

After you extracted the sources, change to project directory and execute these commands:

    # Install missing package dependencies (Gems)
    bundle install

    # Run latest Database migrations
    rake db:migrate

***

## Contents

### Session 1: Configuration. Testing. Gems.

* [[Slides|/sessions/1/Eficode_Academy_Rails_Intermediate_Session_1.pdf]]
* [[Exercise 1 - Factories|/sessions/1/exercise_1_factories.pdf]]
* [[Exercise 2 - Shoulda|/sessions/1/exercise_2_shoulda.pdf]]
* [[Session 1 Walkthrough]]

References:

* [[Initialization - Rails Guides|http://guides.rubyonrails.org/initialization.html]]
* [[Configuring - Rails Guides|http://guides.rubyonrails.org/configuring.html]]
* [[Helpful links for Factories|https://github.com/thoughtbot/factory_girl/wiki/Helpful-Links]]
* [[What is Mocking?|http://en.wikipedia.org/wiki/Mock_object]]
* [[Mocks arent Stubs|http://martinfowler.com/articles/mocksArentStubs.html]]
* [[Railscast on Guard|http://railscasts.com/episodes/264-guard]]
* [[Guard Github page|https://github.com/guard/guard]]
* [[List of available Guards|https://github.com/guard/guard/wiki/List-of-available-Guards]]
* [[Shoulda documentation|http://rubydoc.info/github/thoughtbot/shoulda-matchers/master/frames]]
* [[Gem Versioning and Bundler: Doing it Right|http://yehudakatz.com/2011/05/30/gem-versioning-and-bundler-doing-it-right]]
* [[Using >= Considered Harmful (or, What’s Wrong With >=)|http://yehudakatz.com/2010/08/21/using-considered-harmful-or-whats-wrong-with]]
* [[Rdoc Documentation|http://rdoc.rubyforge.org/RDoc.html]]

### Session 2: Authentication and Authorization

* [[Slides|/sessions/2/Eficode_Academy_Rails_Intermediate_Session_2.pdf]]
* [[Session 2 Walkthrough]]
* [[Exercise 1 - Signing up|/sessions/2/sign_up_exercise.pdf]]
* [[Exercise 2 - Refactoring Reservations|/sessions/2/refactoring_reservations_exercise.pdf]]

References:

* [[Authentication from Scratch Railscast|http://railscasts.com/episodes/250-authentication-from-scratch]]
* [[Devise|https://github.com/plataformatec/devise]]
* [[Clearance|https://github.com/thoughtbot/clearance]]
* [[How To Safely Store A Password|http://codahale.com/how-to-safely-store-a-password/]]
* [[bcrypt-ruby|http://bcrypt-ruby.rubyforge.org/]]
* [[has_secure_password|http://api.rubyonrails.org/classes/ActiveModel/SecurePassword/ClassMethods.html#method-i-has_secure_password]]
* [[Singular resources|http://guides.rubyonrails.org/routing.html#singular-resources]]
* [[Form tag helpers|http://api.rubyonrails.org/classes/ActionView/Helpers/FormTagHelper.html]]
* [[Rails session stores|http://guides.rubyonrails.org/action_controller_overview.html#session]]
* [What Ruby’s ||= (Double Pipe / Or Equals) Really Does](http://www.rubyinside.com/what-rubys-double-pipe-or-equals-really-does-5488.html)

### Session 3: JavaScript, jQuery, Ajax

* [[Slides|/sessions/3/Eficode_Academy_Rails_Intermediate_Session_3.pdf]]
* [[Session 3 Walkthrough]]
* [[Exercise 1 - Dynamic Search Term Placeholder|/sessions/3/search_placeholder_exercise.pdf]]
* [[Exercise 2 - Ajax Search|/sessions/3/ajax_search_exercise.pdf]]

References:

* [The Secret Life of JavaScript Primitives](http://javascriptweblog.wordpress.com/2010/09/27/the-secret-life-of-javascript-primitives/)
* [JavaScript Predefined Core Objects](https://developer.mozilla.org/en/JavaScript/Guide/Predefined_Core_Objects)
* [JavaScript Coercion Demystified](http://webreflection.blogspot.com/2010/10/javascript-coercion-demystified.html)
* [Douglas Crockford's Code Conventions for JavaScript](http://javascript.crockford.com/code.html)
* [JSLint - The JavaScript Code Quality Tool](http://www.jslint.com/)
* [Douglas Crockford's video lecture series on the history of JavaScript, its features, and its use](http://yuiblog.com/crockford/)
* [jQuery](http://jquery.com/)
* [Searchable jQuery Documentation](http://jqapi.com/)
* [jQuery Fundamentals - Free online book](http://jqfundamentals.com/)
* [Rails' jQuery Adapter](https://github.com/rails/jquery-ujs)
* [Rails 3 Remote Links and Forms: A Definitive Guide](http://www.alfajango.com/blog/rails-3-remote-links-and-forms/)
* [Rails 3 Remote Links and Forms Part 2: Data-type (with jQuery)](http://www.alfajango.com/blog/rails-3-remote-links-and-forms-data-type-with-jquery/)
* [Handlebars template engine for JavaScript](http://handlebarsjs.com/)
* [Rails' to_json](http://apidock.com/rails/ActiveRecord/Serialization/to_json)
* [pjax](http://pjax.heroku.com/)
* [pjax-rails](https://github.com/rails/pjax_rails)
* [Introduction to BDD (style of testing used in Jasmine)](http://behaviour-driven.org/Introduction)
* [Jasmine](http://pivotal.github.com/jasmine/)
* [Jasminerice](https://github.com/bradphelan/jasminerice)


### Session 4: Many-to-many Associations, Web Services

* [[Slides|/sessions/4/Eficode_Academy_Rails_Intermediate_Session_4.pdf]]
* [[Session 4 Walkthrough]]
* [[Exercise 1 - Tag Page|/sessions/4/tag_page_exercise.pdf]]
* [[Exercise 2 - Book Covers|/sessions/4/book_covers_exercise.pdf]]

References:

* [has_and_belongs_to_many](http://guides.rubyonrails.org/association_basics.html#the-has_and_belongs_to_many-association)
* [has_many :through](http://guides.rubyonrails.org/association_basics.html#the-has_many-through-association)
* [Choosing Between has_many :through and has_and_belongs_to_many](http://guides.rubyonrails.org/association_basics.html#choosing-between-has_many-through-and-has_and_belongs_to_many)
* [Shoulda matchers in functional tests](http://rubydoc.info/github/thoughtbot/shoulda-matchers/master/ActionController/TestCase)
* [Google Books API](http://code.google.com/apis/books/)
* [IO.read](http://www.ruby-doc.org/core-1.9.3/IO.html#method-c-read)
* [ActiveSupport::JSON](http://api.rubyonrails.org/classes/ActiveSupport/JSON.html)
* [Net::HTTP](http://www.ruby-doc.org/stdlib-1.9.3/libdoc/net/http/rdoc/Net/HTTP.html)
* [rest-client - an alternative HTTP client](https://github.com/archiloque/rest-client)
* [ActiveResource - a RESTful API client included in Rails](http://api.rubyonrails.org/classes/ActiveResource/Base.html)
* [Mocha](http://mocha.rubyforge.org/)
* [A Brief History of Mock Objects](http://www.mockobjects.com/2009/09/brief-history-of-mock-objects.html)


### Session 5: ActionMailer & I18n

* [[Slides|/sessions/5/Eficode_Academy_Rails_Intermediate_Session_5.pdf]]
* [[Session 5 Walkthrough]]
* [[Exercise 1 - Reservation email|/sessions/5/reservation_email_exercise.pdf]]
* [[Exercise 2/Homework - User locale|/sessions/5/homework.pdf]]

References:

* [Rails Guide on ActionMailer](http://guides.rubyonrails.org/action_mailer_basics.html)
* [Mail Gem](https://github.com/mikel/mail)
* [ActionMailer API](http://api.rubyonrails.org/classes/ActionMailer/Base.html)
* [RailsCasts: ActionMailer in Rails 3](http://railscasts.com/episodes/206-action-mailer-in-rails-3)
* [Rails Guide on I18n](http://guides.rubyonrails.org/i18n.html)
* [Rails Locale Data Repository](https://github.com/svenfuchs/rails-i18n)

## Session 6: Security on Rails

* [[Slides|/sessions/6/Eficode_Academy_Rails_Intermediate_Session_6.pdf]]
* [[Session 6 Walkthrough]]
* [[Exercise 1: Mass assignment protection|/sessions/6/mass_assignment_exercise.pdf]]
* [[Exercise 2: Security updates|/sessions/6/security_updates_exercise.pdf]]

References:

* [Ruby on Rails Security Guide](http://guides.rubyonrails.org/security.html)
* [The OWASP Top 10, the top ten web security vulnerabilities](https://www.owasp.org/index.php/Top_10_2010-Main)

* [Mass Assignment Security methods](http://api.rubyonrails.org/classes/ActiveModel/MassAssignmentSecurity/ClassMethods.html)
* [Article about mass assignment security](http://blog.mhartl.com/2008/09/21/mass-assignment-in-rails-applications/)
* [Github's response to the exploited mass assignment security vulnerability](https://github.com/blog/1068-public-key-security-vulnerability-and-mitigation)

* [Active Record serialization options](http://api.rubyonrails.org/classes/ActiveRecord/Serialization.html)

* [Active Record Session Store](http://api.rubyonrails.org/classes/ActiveRecord/SessionStore.html)

* [Should all web traffic be encrypted?](http://www.codinghorror.com/blog/2012/02/should-all-web-traffic-be-encrypted.html)
* [Configuring Rails 3 to use HTTPS and SSL](http://www.simonecarletti.com/blog/2011/05/configuring-rails-3-https-ssl/)
* [SSL on Heroku](https://devcenter.heroku.com/articles/ssl)

* [Cookies in Rails](http://api.rubyonrails.org/classes/ActionDispatch/Cookies.html)
* [Ruby Base64 Library](http://www.ruby-doc.org/stdlib-1.9.3/libdoc/base64/rdoc/index.html)

* [The Firesheep session hijacking tool](http://codebutler.com/firesheep)

* [SQL Injection Wikipedia article](http://en.wikipedia.org/wiki/SQL_injection)
* [SQL Injection cheatsheet](http://ferruh.mavituna.com/sql-injection-cheatsheet-oku/)
* [The Active Record Query Interface (doing SQL in a safe way)](http://guides.rubyonrails.org/active_record_querying.html)

* [Cross-site scripting (XSS) Wikipedia article](http://en.wikipedia.org/wiki/Cross-site_scripting)
* [XSS Cheatsheet](http://ha.ckers.org/xss.html)
* [RailsCast: XSS Protection in Rails 3](http://railscasts.com/episodes/204-xss-protection-in-rails-3)


* [The Ruby on Rails blog](http://weblog.rubyonrails.org/)
* [The Ruby on Rails security mailing list](https://groups.google.com/forum/?fromgroups#!forum/rubyonrails-security)
* [ruby-lang.org news](http://www.ruby-lang.org/en/news/)
* [ruby-lang.org security page](http://www.ruby-lang.org/en/security/)


## Session 7: Performance and Caching

* [[Slides|/sessions/7/Eficode_Academy_Rails_Intermediate_Session_7.pdf]]
* [[Session 7 Walkthrough]]
* [[Homework: Fragment caching|/sessions/7/homework_fragment_caching.pdf]]

References:

* [Heroku config variables](https://devcenter.heroku.com/articles/config-vars)
* [Profiling Ruby With Google's Perftools](http://www.igvita.com/2009/06/13/profiling-ruby-with-googles-perftools/)
* [Ruby on Rails Performance Testing Guide](http://guides.rubyonrails.org/performance_testing.html)
* [Great slideset about Rails performance](http://www.slideshare.net/ihower/rails-performance)
* [Screencast on Scaling Rails](http://railslab.newrelic.com/scaling-rails)
* [Ruby on Rails Guide on Caching](http://guides.rubyonrails.org/caching_with_rails.html)
* [Scaling Rails ScreenCast - Memcached](http://railslab.newrelic.com/2009/02/19/episode-8-memcached)