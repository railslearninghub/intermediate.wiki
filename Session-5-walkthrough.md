## ActionMailer (Slide 4)

Sending emails is a crucial part in most of the modern Web applications today. Rails provides a great support for sending and receiving emails with its _Action Mailer_ framework. _Action Mailer_ uses a [Mail Gem](https://github.com/mikel/mail), which is a Ruby library designed to handle mail operations.

By default, Rails will try to send emails via [SMTP (Simple Mail Transfer Protocol)](http://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol)  daemon listening on port 25 on localhost. If your hosting provider does not have SMTP available, you may send emails through _sendmail_ or external SMTP service. _Most serious production deployments use third-party SMTP services that specialize in delivering automated email, avoiding user spam filters and blacklists. (Chapter 16 ActionMailer - The Rails 3 Way 2nd edition)_. For instance, you have several alternatives:

* [Gmail](http://gmail.com/) - Not recommended for production use with massive email distribution
* [Sendgrid](http://sendgrid.com/) - Scalable hosted email infrastructure with real-time analytics
* Your corporate SMTP

As you might remember, we have seen a development environment configuration option **config.action_mailer.raise_delivery_errors**, which is set to false. This means we do not care if mailer can't send emails, so we can go ahead and implement our first mailer.

### Generating a mailer

ActionMailer behaves a lot like an ActionController and shares a lot of the same code. This also means we will use the same patterns as in controllers to define the methods and instance variables making them available to the Mailer views.

We will create our first mailer to send emails when Users signs up. Hence, let us generate one with a help of Rails generator:

    rails g mailer user_mailer
    
Similarly to controllers, the generator creates us stubs for:

* `app/mailers/user_mailer.rb` - Mailer that creates and configures an email
* `app/views/user_mailer/` - A directory with email views
* `test/functional/user_mailer_test.rb` - Functional test for the mailer

We also want to include a link to login page in an email. However, we would need to postpone it a bit and configure the host. 


### Configuring host

When using named routes, such as `new_session_path`, Rails will create relative paths. However, in case of an email, we want Rails to generate a full URL to the page. Hence, we need a global configuration of the ActionMailer default host. Let's create our initializer, which will setup this setting. As you remember, initializers are stored in `config/initializers` directory and loaded when Rails bootstraps. So, create a file `config/initializers/setup_mail.rb` with the following contents:

    ActionMailer::Base.default_url_options[:host] = "localhost:3000"
   
You might question, how will the hostname work in production? We will fix it later, keep reading!

### Testing and implementing our mailer

We will first write our tests for the actual mail delivery. Open `test/functional/user_mailer_test.rb` and put the following code:

    setup do
      @user = Factory(:user)
    end

    should "deliver welcome email" do
      mail = UserMailer.welcome_email(@user)
      assert_equal [@user.email], mail.to
      assert_equal 'Welcome to Library', mail.subject
      assert_match /Sign in at:.+\/session\/new/, mail.body.encoded
    end

The above code:

  * Instantiates a mail object. Notice how we call the method of the mailer. We also pass the user object, which will be used to find a _to_ address and probably some more information about the user in an email.
  * Then it asserts that the email we are sending to is the one of the provided user object.
  * Then it asserts the subject we want and the body has a path to Login page.
  
To make the tests pass, let us implement our `app/mailers/user_mailer.rb`.

    def welcome_email(user)
      @user = user
      mail(:to => "#{user.email}", :subject => "Welcome to Library")
    end
  
As you noticed, we accept a user object and create an instance variable, which is used in the Mailer view. Then, we simply create a mail object with _to_ address and the _subject_.

We now have a mail object creation with `UserMailer.welcome_email(@user)` code, however we aren't sending any emails. `mail()` only creates an email, but does not deliver it. This allows you to postpone the delivery and helps in testing.

Since, mail sending is more appropriate for Controller layer, we will send email in `UsersController#create`, right after successfully saving a user object. Hence, let's test it before implementing, `test/functional/users_controller_test.rb`:

    
    should "create a user when given valid parameters" do
      assert_difference "User.count", +1 do
        assert_difference 'ActionMailer::Base.deliveries.size', +1 do
          post :create, user: {email: 'jane@company.com',
                               password: 'catsanddogs',
                               password_confirmation: 'catsanddogs'}
          welcome_email = ActionMailer::Base.deliveries.last
          assert_equal 'jane@company.com', welcome_email.to[0]
          assert_response :redirect
          assert_redirected_to root_path
          assert flash[:notice]
        end
      end
    end
  
In the code above, we have updated the previous test and added one more block to assert the difference on the `ActionMailer::Base.deliveries`, which is in test mode, an array of all emails to be send out. Moreover, we are ensuring the email is sent to the correct user email address. We do not need to test the actual email, which is already tested in the `user_mailer_test`.

Now, implement the mail sending logic. Open up the `app/controllers/users_controller.rb` and update the create action:

    ...
    if @user.save
      UserMailer.welcome_email(@user).deliver
      ...

As you noticed, the `deliver` method is the one that sends an email. Our tests should pass now, however, let's add the view now and see how it works in the browser.

Create `app/views/user_mailer/welcome_email.text.erb`:

    Welcome to Library!

    You have successfully registered. 

    Sign in at: <%= new_session_url %>

    P.S. Keep on reading the books!
  

The code above is self-descriptive, however, notice we used _.text.erb_ as the file extension. As the ActionController, ActionMailer can generate different email views (text/plain and html), which we will see later.

Open the browser, sign up and see an email information in the Rails console. It should have headers and other email attributes we defined.


### Setting up Gmail

So far we haven't really got any email, but only saw them in the console. Since creating a Gmail account is free and easy, we will use it in this session to send our emails.  Let's add these settings to `config/initializers/setup_mail.rb`:

    ActionMailer::Base.smtp_settings = {
      :address              => "smtp.gmail.com",
      :port                 => 587,
      :domain               => "gmail.com",
      :authentication       => "plain",
      :enable_starttls_auto => true,
      :user_name            => "eficode.academy@gmail.com",
      :password             => "secret"
    
    ActionMailer::Base.default_url_options[:host] = "localhost:3000"
    Mail.register_interceptor(DevelopmentMailInterceptor) if Rails.env.development?
    
There are several notes to the code above:

* There are more configuration options available at [ActionMailer API](http://api.rubyonrails.org/classes/ActionMailer/Base.html)
* `default_url_options` sets default host used in all mailers
* `register_interceptor` is called before mail is sent. Here we want to send all mails to specific email for further debugging in development mode

Now, we need to create our Mail interceptor. We will place it under `lib/development_mail_interceptor.rb`:

    class DevelopmentMailInterceptor
      def self.delivering_email(message)
        message.subject = "#{message.to} #{message.subject}"
        message.to = "eficode.academy@gmail.com"
      end
    end

Let's test we are getting emails now!


### Refactoring configuration settings

There are several places where we could refactor our code now. The configuration of the _from_ address and the _host_ could be extracted to a separate initializer. This way, we could have different settings for development and production environments. The common way of handling it, is adding a YAML file with application wide settings and creating an initializer, which will load settings and assign to the globally available constant. Since, the YAML file with application settings, will contain passwords, we _must_ not put it to Version Control. Hence, we will only commit a sample setting file and a `.gitignore` line. When other developers cloned this repository, they can create the file themselves or you can find other means to securely share this file.

First, create a `config/settings.yml` file:

    common: &common_settings
      from_email: Eficode Library <no-reply@library.eficode.com>
      smtp_username: eficode.academy@gmail.com
      smtp_password: secret

    production:
      <<: *common_settings
      host: library.eficode.com

    development: &non_production_settings
      <<: *common_settings
      host: localhost:3000

    test:
      <<: *non_production_settings


Now add, this line to `.gitignore` file:

    config/settings.yml


Now create a sample settings file, `config/settings.sample.yml`:

    common: &common_settings
      from_email: Configure your email <from@example.com>
      smtp_username: SMTP username
      smtp_password: SMTP password

    production:
      <<: *common_settings
      host: Production hostname

    development: &non_production_settings
      <<: *common_settings
      host: localhost:3000

    test:
      <<: *non_production_settings

Then, we need an initializer that will load settings into constant. Create a file under `config/initializers/0_load_config.rb`:

    CONFIG = YAML.load_file("#{Rails.root.to_s}/config/settings.yml")[Rails.env].symbolize_keys
    
The code above will load a _settings.yml_ file for current Rails environment and symbolize hash keys. We have used _0_ in front of the file name to be loaded first, so that the settings are available in all other initializers.

Finally, we can refactor our code to use these settings. Update `config/initializers/setup_mail.rb`:

    ActionMailer::Base.smtp_settings = {
      :address              => "smtp.gmail.com",
      :port                 => 587,
      :domain               => "gmail.com",
      :authentication       => "plain",
      :enable_starttls_auto => true,
      :user_name            => CONFIG[:smtp_username],
      :password             => CONFIG[:smtp_password]
    }

    ActionMailer::Base.default_url_options[:host] = CONFIG[:host]
    Mail.register_interceptor(DevelopmentMailInterceptor) if Rails.env.development?

Also, update `app/mailers/user_mailer.rb`:

    default from: CONFIG[:from_email]
    ...


Test that everything still works!


## Exercise 1

Add functional test to `test/functional/user_mailer_test.rb` with a book instance variable in setup block:

    setup do
      @user = Factory(:user)
      @book = Factory(:book, title: 'Rails recipes')
    end

    should "deliver reservation confirmation" do
      mail = UserMailer.reservation_confirmation(@user, @book)
      assert_equal [@user.email], mail.to
      assert_equal "Rails recipes book reservation", mail.subject
      assert_match /"Free" at:.+\/books\/#{@book.id}/, mail.body.encoded
    end
    
Add an email view in `app/views/user_mailer/reservation_confirmation.text.erb`:

    <%= @book.title %> book has been successfully reserved.

    When returned the book, do not forget to mark it as "Free" at: <%= book_url(@book) %>
    
Implement a reservation confirmation in `app/mailers/user_mailer.rb`:

    def reservation_confirmation(user, book)
      @user = user
      @book = book
      mail(:to => "#{user.email}", :subject => "#{@book.title} book reservation")
    end
    
Update functional test "create reservation with valid parameters" in `test/functional/reservations_controller_test.rb`, so it tests that email is sent to the reserver:

    test "create reservation with valid parameters" do
      assert_difference("Reservation.count", +1) do
        assert_difference 'ActionMailer::Base.deliveries.size', +1 do
          post :create, book_id: @book.id
          reservation_email = ActionMailer::Base.deliveries.last
          assert_equal @user.email, reservation_email.to[0]
          assert_response :redirect
          assert_redirected_to book_path(@book)
          assert flash[:notice]
        end
      end
    end

Update "create" action in `app/controllers/reservations_controller.rb` so that it sends reservation confirmation email:

    ...
    if @reservation.save
      UserMailer.reservation_confirmation(current_user, @book).deliver
      ...


## ActionMailer views

As you have seen already, ActionMailer views are located in `app/views/mailer_class`.

Moreover, as mentioned already, ActionMailer shares lots of functionality with ActionController, hence we can use similar `respond_to` blocks. For instance:

    def welcome_email
      @user = user
      mail(:to => "#{user.email}", :subject => "Welcome to Library") do |format|
        format.html { render 'another_template' }
        format.text { render text: 'Render text' }
      end
    end

You can also define layouts as in controllers. 

For instance:

    class UserMailer < ActionMailer::Base
      layout 'awesome' # use awesome.(html|text).erb as the layout
    end
  
Or,

    def welcome_email
      @user = user
      mail(:to => "#{user.email}", :subject => "Welcome to Library") do |format|
        format.html { render :layout => 'my_layout' }
        format.text
      end
    end

The above allows us to easily add html view for an email. Add a new file `app/views/user_mailer/reservation_confirmation.html.erb`:

    <p><strong><%= @book.title %></strong> book has been successfully reserved.</p>

    <p>When returned the book, do not forget to mark it as "Free" at: <%= book_url(@book) %></p>
    
Test and verify you get the book title in bold.


## Sending email attachments

Email attachments can be added either inline in an HTML email or as an attachment. 

To add an attachment, update `app/mailers/user_mailer.rb`:

    def welcome_email(user)
      @user = user  
      attachments['books.png'] = File.read(Rails.root.join('app', 'assets', 'images', 'books.png'))
      mail(:to => "#{user.email}", :subject => "Welcome to Library")
    end
    
Notice, the mail generation is the last expression in the method. Otherwise, it won't pick up an attachment.

# I18n - Internationalization (Slides 6-8)

Ruby I18n (shorthand for Internationalization) gem is shipped with Ruby on Rails, which provides an easy-to-use framework for translating your application or providing multi-language support. 

**The process of internationalization**: Abstract all string and other locale-specific parts of your application (such as dates and currency formats) out of the codebase into a locale file. 

**The process of localization**: Provide translations and localized formats for the abstractions created during internationalization. 

## Localized views

The simplest way to translate a view is to add a locale based files. For instance, adding `app/views/site/index.es.html.erb` will be only shown for :es locale. If locale is set to default (:en), Rails will use `app/views/site/index.html.erb`.

This technique is mainly useful for content-heavy pages. However, if your pages do not have much static content, it is better to abstract strings and use translation helpers.

## Translation helpers

There are two helpers available for you in views to make translations:

* `localize (*args)` aliased to `l` or `I18n.l` - Localize Date and Time object to local formats
* `translate (*args)` aliased to `t` or `I18n.t` - Lookup text translations

## Configuration

Rails loads `.yml` and `.rb` files automatically from `config/locales`. The default locale is English, therefore when a new Rails application is created you already have `config/locales/en.yml` file, where you can override Rails default translations.

It is also possible to change default locale in `application.rb`, as we have seen in the 1st session.

    # The default locale is :en and all translations from config/locales/*.rb,yml are auto loaded.
    # config.i18n.load_path += Dir[Rails.root.join('my', 'locales', '*.{rb,yml}').to_s]
    # config.i18n.default_locale = :de


When, translation helpers are called, Rails looks up `config/locales` for the current locale. 

For example, let's add a simple translation for "Search by title" in our `app/views/books/index.html.erb` file. 

First, create internationalize it:

    <%= search_field_tag :query, params[:query], placeholder: t('books.index.search_button_placeholder') %>

Then, add the localization for it in `config/locales/en.yml`:

    en:
      hello: "Hello world"

      books:
        index:
          search_button_placeholder: "Search by title"
          
`translate` helper also allows you to automatically scope the key provided to the current partial, if the key starts with a period. This technique is called "lazy lookups", which makes it less repetitive to translate many keys within the same partial. 

For instance, we could update to use scope and it will automatically use `books.index.search_button_placeholder` key:

    <%= search_field_tag :query, params[:query], placeholder: t('.search_button_placeholder') %>


## Setting and passing the locale

If you want to support multiple languages, you would somehow need to set the default locale for the user. There are a number of ways to do it:

* Setting locale from URL params (Ex.: http://eficode.com?locale=fi)
* Setting locale from Domain (Ex.: http://eficode.fi or http://fi.eficode.com)
* Setting locale from the Client Supplied Information
* Using GeoIP Database
* User profile option

In this session we will look at "Setting local from Client Supplied Information". If you want another approach to set the locale, read the [http://guides.rubyonrails.org/i18n.html#setting-and-passing-the-locale](Setting and Passing the Local from Rails Guides).

We will use `HTTP_ACCEPT_LANGUAGE` header set by the browser to determine the locale to use. There is a gem called [http_accept_language](https://github.com/iain/http_accept_language) that finds out locale the user prefers. So, let's install it first.

   gem 'http_accept_language'
   bundle install

Now open `app/controllers/application_controller.rb` and add the following code:

    before_filter :set_locale
    
    protected

    def available_locales
      %w( en fi )
    end
    
    private
    
    def set_locale
      I18n.locale = request.compatible_language_from(available_locales) || I18n.default_locale
      logger.debug "* Locale set to '#{I18n.locale}'"
    end

The `set_locale` method will be run before each request. It will use `http_accept_language` gem to find user preferred locale and our available locales (union). If it does not find it, the I18n default locale is set. Lastly, `logger.debug` will print out to console which locale is set.

Now, if you are on Chrome, open `Preferences -> Under the Hood -> Languages and Spell-checker Settings` and add Finnish as your first preferred language (if it is already, add English) and refresh the browser. You should see that Rails adds a `<span class="translation_missing"">` around the missing translation text.
  
  
## Internationalizing your Application

Now, when the I18n is setup, it is time to internationalize our application. Let us translate a few as an example.

First add the translations to `config/locales/en.yml`:

    flash:
      books:
        new:
          error: "No book found by that ISBN"
        create:
          notice: "Book created"
        update:
          notice: "Book saved"
        destroy:
          notice: "Book deleted"

In `app/controllers/books_controller.rb` replace flash messages:

    def new
      ...
      flash[:error] = t('flash.books.new.error')
      ...
    end
    
    def create
      ...
      flash[:notice] = t('flash.books.create.notice')
      ...
    end
    
We can keep replacing all the flash messages with these translations. However, to make things simpler, we could create a helper to set the flash messages. Open, `app/controllers/application_controller.rb` and add the following method:

    # Sets i18n flash message
    def set_flash_message(status, now = false)
      message = I18n.t("flash.#{current_controller}.#{current_action}.#{status.to_s}")
      if message.present?
        now ? flash.now[status] = message : flash[status] = message
      end
    end
    
Now, instead of doing this:

    flash[:notice] = t('flash.books.create.notice')
    
We could simply do this:

    set_flash_message(:notice)
    
If you want flash.now, then you do this:

    set_flash_message(:notice, true)
    
    
### Passing variables to translations

Sometime you need to pass a variable to translation to have a dynamic text. You can do it easily by providing a Hash to translation helper:

    t("hello_name", name: "Tero")
    
    # en.yml
    en:
      hello_name: "Hello, %{name}!"

Let's update one of our flash messages to use a variable. First, we will add support for variable in our `set_flash_message` helper:

    def set_flash_message(status, opts = {})
      message = I18n.t("flash.#{controller_name}.#{action_name}.#{status.to_s}", opts)
      
Now, we can update our _create_ action in `books_controller.rb` to pass a book title:

    set_flash_message(:notice, {title: @book.title})



## Pluralization

Rails automatically pluralizes strings in English. However, other languages may have different pluralization rules. Hence, in order to localize pluralization, we need to define translations.

For instance, we could add pluralization for "message" string:

    I18n.backend.store_translations :en, :inbox => {
      :one => '1 message',
      :other => '%{count} messages'
    }
    I18n.translate :inbox, :count => 2



## Translating ActiveRecord models

ActiveRecord models can be also translated, including attributes, errors, etc.

For instance, we could add custom translation for ISBN validation error:

    en:
      activerecord:
        models:
          book:
            title:
              taken: Book with this title already exists
              
              

# Resources

* [Rails Guide on ActionMailer](http://guides.rubyonrails.org/action_mailer_basics.html)
* [Mail Gem](https://github.com/mikel/mail)
* [ActionMailer API](http://api.rubyonrails.org/classes/ActionMailer/Base.html)
* [RailsCasts: ActionMailer in Rails 3](http://railscasts.com/episodes/206-action-mailer-in-rails-3)
* [Rails Guide on I18n](http://guides.rubyonrails.org/i18n.html)
* [Rails Locale Data Repository](https://github.com/svenfuchs/rails-i18n)
