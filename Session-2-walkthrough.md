# Overview

One of the key things missing in our Library application is that we don't know who our users are. This session is all about fixing that: We're going to implement one of the most common functionalities in web applications: User authentication and authorization.

The following new features will be added:

* Signing up
* Logging in and out

Also, we are going to refactor our reservations so that a reservation will be made for the logged in user, instead of asking for an email address. Also, we'll restrict the freeing of reservations so that only the user who has made a reservation can free it.

# Libraries

We are going to implement authentication from scratch, by defining our own models, controller, and views. This is a good way to figure out how everything works, and is of course completely customizable to our needs.

There are also many gems available, which help building authentication without doing so much work. We highly recommend checking these out when building real world applications. A couple of decent alternatives are:

* Devise - Is probably the most commonly used authentication/authorization library for Rails. Very fully featured and versatile, though not very simple and feels a bit "magical" sometimes. 
* Clearance - A simpler alternative.

# The User Model

Let's get right to it, by generating a model to hold our users:

    rails g model User email:string password_digest:string

Our users will have email addresses and passwords. But we will _not_ store their passwords in the database. We will instead store something called password_digest. What is that all about?

The main idea is that webapps or other services should never store passwords in plain text. There have been many occasions in the last few years when someone has broken into the database of some web application, and stolen people's passwords. If you store passwords in clear text, and someone breaks in, you have not only compromised the users' credentials for your application, but also for any other applications where people might be using the same password. They won't be happy about that.

Instead, we should store _hashed_ versions of the passwords. By hashing we mean applying a cryptographic function to a password (like "password123") to get a hash digest of that password (like "230zfnelr2414i24zn32lnar2"). We store this hash digest in the database. What's important about hashing is that:

1. Each time the same string is hashed, we get the same hash
2. It is (practically) impossible to restore the original string from the hash.

So, when a user registers to our system, we get the hash digest of the password they gave and save that to the database. Later when the user logs in to the system, we also get the hash digest of the password they gave when logging in, and check if that is the same as the hash in the database. This way we never need to store their actual password anywhere.

Rails uses the bcrypt algorithm for hashing passwords, and does it for us automatically when we set things up right. So let's do that now.

First, we should install the bcrypt-ruby gem for our application. There is already a commented line for it in our Gemfile, so find that line and uncomment it:

    gem 'bcrypt-ruby', '~> 3.0.0'

Next, we should annotate the User model so that Rails knows it should manage password hashing for it. We can do it by calling the "has_secure_password" method in the class body. We should also add a couple of attributes to it, which will not be saved to the database but will be used in our forms: "password" and "password_confirmation".

After these changes, our User model should look like this:

    class User < ActiveRecord::Base
  
      has_secure_password
  
      attr_accessible :email, :password, :password_confirmation
  
    end

Next, let's run our migrations, so that the users table will be added to our development database:

    rake db:migrate
    
We can now play with the User model in the Rails console, to see what's going on with the password:

    rails console

    u = User.new(password: 'mypass')
    u.save # Will save the user to the database
    u = User.first # Load the user we just saved
    u.password_digest # Returns the hash digest of the password we just gave
    u.password # Returns nil since we're not storing the original password
    u.authenticate('mypass') # Authenticates the user, by hashing the argument and returning the user if it matches the digest in the database
    u.authenticate('nopass') # Returns nil, since the password hash won't match the original one

    User.delete_all # Clean up the users table

Users will use their email addresses as the user names. For this to work, we need to validate that they give an email address when they log in, and that the email addresses are unique.

First, let's add some unit tests to check that these rules apply:

In test/factories/users.rb:

    FactoryGirl.define do
  
      sequence :email do |n|
        "info#{n}@eficode.fi"
      end
  
      factory :user do
        email
        password 'infopass'
      end
  
    end


In test/unit/user_test.rb:

    context 'user instance' do
    
      subject { Factory(:user) }
      
      should validate_presence_of   :email
      should validate_uniqueness_of :email
      
    end

Next, let's make these tests pass by adding the validation rules to the User model. We can do that by adding a single line.

In app/models/user.rb:

    validates :email, presence: true, uniqueness: true
    
# Signing Up

We want people to be able to sign up / register to the library. For this, we should add a sign up page and an action that processes that page. By following RESTful conventions, these map to the following operations and resources:

* GET /users/new     - For showing the sign up form
* POST /users        - For creating a new user

Let's first generate the controller for signing up. Since we're building this in a RESTful way, we'll call it UsersController, since it's handling user resources:

    rails generate controller users
    
Next, let's add the resourceful routes for users, in config/routes.rb:

    resources :users

Now let's add a test suite for the sign up process, both for the new and create actions. This is really quite similar to creating books.

In test/functional/users_controller_test.rb:

    context "sign up" do
    
      should "show the new user page" do
        get :new
        assert assigns(:user)
        assert assigns(:user).new_record?
      end
      
      should "create a user when given valid parameters" do  
        post :create, user: {email: 'jane@company.com',
                             password: 'catsanddogs',
                             password_confirmation: 'catsanddogs'}

        assert_response :redirect
        assert_redirected_to root_path
        assert flash[:notice]

        # Check that a user with the given email and password now exists in the database
        user = User.find_by_email('jane@company.com')
        assert user
        assert user.authenticate('catsanddogs')
      end
      
      should "not create a user with invalid parameters" do
        post :create, user: {password: 'catsanddogs', password_confirmation: 'catsanddgs'}

        assert_response :success
        assert_template :new
        assert assigns(:user)
        assert !assigns(:user).valid?
      end
      
    end
  
    
# Solution for Exercise 1: Implementing signup

The new action implementation is simple, in app/controllers/users_controller.rb:

    def new
      @user = User.new
    end

The new view is pretty similar to the new book form, for example. Just with different models and fields.
   In app/views/users/new.html.erb:
   
    <h1>Sign Up</h1>

    <%= form_for @user do |f| %>

      <% unless @user.errors.empty? %>
        <div class="alert-message block-message error">
          <h2>Please check the following information</h2>
          <ul>
            <% @user.errors.full_messages.each do |msg| %>
              <li><%= msg %></li>
            <% end %>
          </ul>
        </div>
      <% end %>
     
      <fieldset>
        <div class="clearfix">
          <label>Email:</label>
          <div class="input">
            <%= f.text_field :email %>
          </div>
        </div>
        <div class="clearfix">
          <label>Password:</label>
          <div class="input">
            <%= f.password_field :password %>
          </div>
        </div> 
        <div class="clearfix">
          <label>Password confirmation:</label>
          <div class="input">
            <%= f.password_field :password_confirmation %>
          </div>
        </div>
      </fieldset>
     
      <div class="actions">    
       <%= f.submit "Sign up", class: 'btn primary' %>
      </div>

    <% end %>

The create action is also similar to what we've seen before. In app/controllers/users_controller.rb:

    def create  
      @user = User.new(params[:user])
      if @user.save
        flash[:notice] = "Welcome!"
        redirect_to root_path
      else
        render :new
      end
    end

Now we have a fully functional sign up / registration feature, which both passes our tests and can be used from the browser.

One thing to notice here is that a feature like "sign up" is really just about creating resources - particularly User resources. We can follow the same controller/action organization and coding patterns as we did for books.

# Logging In

When users have signed up for our application, presumably they'll also want to log in to it.

We can also model logging in and out of the system using RESTful conventions: This is really about managing session resources, with URLs and methods like:

* GET /session/new   - For showing the login form
* POST /session      - For logging in
* DELETE /session    - For logging out

Notice that the URLs say "session" - a singular term - instead of "sessions" in plural. One user always have at most one session. In Rails terminology, this is called a singular resource.

We will not actually add a Session model to our application, since the session is not anything persistent, it is just an authentication and authorization mechanism. So far, all of our resources have been backed by actual ActiveRecord models (Book and Reservation), but this does not always have to be the case.

Let's start implementing login by adding a controller:

    rails generate controller sessions
    
We'll also need resourceful routes for sessions, in config/routes.rb

    resource :session
    
Notice that we're using the singular form here. This is how we define a singular resource in Rails.

Let's add a test for the login form. It's not really very interesting, we just want to check that it does not fail. In test/functional/sessions_controller_test.rb:

    context "login" do
    
      should "show the login page" do
        get :new
        assert_response :success
      end
    
    end
    


Next, let's make that test pass by adding an action and a view. The action is also not very interesting.
In app/controllers/sessions_controller.rb:

    def new
    end
    
The view is a bit more interesting, though. In app/views/sessions/new.html.erb:

    <h1>Log In</h1>

    <%= form_tag session_path do %>

      <fieldset>
        <div class="clearfix">
          <label>Email:</label>
          <div class="input">
            <%= text_field_tag :email, params[:email] %>
          </div>
        </div>
        <div class="clearfix">
          <label>Password:</label>
          <div class="input">
            <%= password_field_tag :password %>
          </div>
        </div>
      </fieldset>

      <div class="actions">
        <%= submit_tag "Log in", class: 'btn primary' %>
      </div>

 <% end %>

For the most part, this is similar to what we've seen before, but there are a few differences, because of the fact that the form is not for an actual model object:

* We're using the form_tag helper instead of form_for. Whereas form_for takes an ActiveRecord model, form_tag just takes a URL.
* For the fields, we're using Rails's form tag helpers (***LINK***) instead of form field helpers (each helper method ends with _tag). The difference is that for these, we don't need an ActiveRecord object, but instead we give the method two argument:
  * The name of the form field (what it will be called in the params hash in our action).
  * The default value for the form field.

We now have a login form, but nothing to actually process the login action. Let's add some tests for the create action, in test/functional/sessions_controller_test.rb, login context:

    setup do
      @user = Factory(:user)
    end
    
    should "login when given correct credentials" do
      post :create, email: @user.email, password: 'infopass'
  
      assert_response :redirect
      assert_redirected_to root_path
  
      assert session[:user_id]
    end

    should "not login with a non-existing user" do
      post :create, email: 'no.such@user', password: 'huh'
  
      assert_response :success
      assert_template :new
  
      assert session[:user_id].nil?
    end

    should "not login when given an invalid password" do
      post :create, email: @user.email, password: 'evil'
  
      assert_response :success
      assert_template :new
  
      assert session[:user_id].nil?
    end

And next, let's make these tests pass, in app/controllers/sessions_controller.rb:

    def create
      user = User.find_by_email(params[:email])
      if user && user.authenticate(params[:password])
        session[:user_id] = user.id
        redirect_to root_path
      else
        flash[:error] = "Email or password is invalid"
        render :new
      end
    end
    
Here we first check two conditions:

* A user is found with the given email.
* The password digest for that user is the same as the digest for the given password.

If these conditions hold, we set the id of the user to the _session_. The session in Rails is a Hash-like data structure, which can hold information for as long as the user keeps using the application and does not close their browser or log out. So, after the login, we'll know who's using the application by checking what the value of session[:user_id] is.

Note: The session is actually stored in a cookie in an encrypted form. Read more about session management in Rails here: http://guides.rubyonrails.org/action_controller_overview.html#session

# Logging Out

Now our users can sign up and log in, but they have no way to log out yet. Let's add that.

Firstly, there should probably be a link somewhere for logging out of the application. The top navigation bar looks like a good place for it, so let's add it there. In app/views/layouts/application.html.erb, find the topbar element, and after the "Library" link, add the following:

    <span class="pull-right"> <ul class="nav"> <li> <%= link_to "Log out", session_path, method: :delete %> </li> </ul> </span>

This is mostly just tags for making things look nice in Twitter Bootstrap, but the key is the link_to call in the middle: Logging out is sending a DELETE request to the singular session resource.

Next, let's add a functional test for the actual logout functionality,
in test/functional/sessions_controller_test.rb:

    context "logout" do
    
      setup do
        session[:user_id] = Factory(:user)
      end
      
      should "log out" do
        delete :destroy
  
        assert_response :redirect
        assert_redirected_to new_session_path
        assert session[:user_id].nil?
      end
    end
    
And let's just implement this action, in app/controllers/sessions_controller.rb:

    def destroy reset_session redirect_to new_session_path end

We're clearing the user's session and sending them back to the login page. The reset_session method clears everything that might be in the user's current session, and creates a new session for them. This of course also gets rid of the :user_id in the session - so they're no longer logged in.

Note that although the method is called reset_session, this has nothing to do with the fact that our controller is called SessionsController, the method is talking about the _Rails/HTTP session_, not our session resource, which just happens to be called the same.

Now a logged in user is able to log out by clicking the link. But they're still seeing the "Log out" link in the top bar. They should probably see some other links like "Log in" and "Sign up" instead, so let's fix that.

# Finding Out Who's Logged In

First we need some easy way to find out whether a user is logged in or not. We could do that by checking session[:user_id] everywhere, but we can probably do a bit better than that. What we want is a method called "current_user", which can be called from controllers or views, and which will return a User object for the current user, or nil if the user has not logged in.

Let's add some tests first. We're going to add them to SessionsControllerTest, although they will be accessible from anywhere, and will be actually defined in our ApplicationController. Since we don't have a test class for ApplicationController, this should be as good a place as any. In test/functionals/sessions_controller_test.rb:

    context "current_user" do
      
      setup do
        @user = Factory(:user)
      end
      
      should "return the logged in user when logged in" do
        session[:user_id] = @user.id
  
        assert_equal @controller.send(:current_user), @user
      end

      should "return nil when not logged in" do
        assert @controller.send(:current_user).nil?
      end
      
    end

A couple of things to note:

* The @controller instance variable in functional tests will hold the controller object under test.
* The current_user method will actually be private, so we can't call it directly. We need to "cheat" the visibility rules, by using the Ruby "send" method. This method is defined for every object. It takes a symbol as an argument and finds a method from the object whose name matches that symbol - whether it is private or not.
  
Let's implement current_user by adding it to ApplicationController (the superclass for all our controllers).
In app/controllers/application_controller.rb:

    private
    
    def current_user
      @current_user ||= User.find(session[:user_id]) if session[:user_id]
    end
    helper_method :current_user
    
Notes:

* The method returns a User object, which matches the :user_id variable in the session, _if_ there is such a variable in the session.
* The method also assigns that User object to the @current_user instance variable, and if the method is later called, just returns the value of that instance variable.
  The ||= operator is commonly used for caching in Rails. It means that if the left-side argument is not nil or false, return that. If it is nil or false, evaluate the right-side argument, assign it as the value of the left-side argument, and return it.
* With helper_method we're saying that we also want to expose this method to views, so they can call it.

Now we're ready to update the links in our top bar. Replace the contents of the <ul> tag with this:
  
    <% if current_user %>
      <li>
        <%= link_to "Log out", session_path, method: :delete %>
      </li>            
    <% else %>
      <li>
        <%= link_to "Log in", new_session_path %>
      </li>
      <li>
        <%= link_to "Sign up", new_user_path %>
      </li>
    <% end %>
    
# Authorization

Now we have a fully functional authentication system: User can sign up, log in, and log out. However, we're not doing any _authorization_ yet. That is, we're not actually checking anywhere that a user has logged in.

In Rails, authorization is most often done using before_filters. So, we want to make it so that users must log in to our application to be able to use it. So let's add a filter to our ApplicationController. In app/controllers/application_controller.rb:

    before_filter :authorize

    # ... Other code ...

    private

    def authorize
      redirect_to new_session_path if current_user.nil?
    end

What we're saying here is that before any action is performed, check that the current user is not nil. If it is nil, redirect to the login page without actually performing the action.

If we now try to use the application, it will redirect us to the login page, but it will also fall into something called a "Redirect loop", which the browser will complain about. This is because our *login controller* is now also using this filter and *redirecting to itself* each time. This is not what we want.

We want to disable the login check for the log in features. We can do that by skipping the before filter for these actions. In app/controllers/sessions_controller.rb:

    skip_before_filter :authorize, only: [:new, :create]
   
The same is true for signing up, in app/controllers/users_controller.rb:

    skip_before_filter :authorize, only: [:new, :create]

Notice that we're adding authorization to everything by default, and then explicitly defining those actions where we don't actually want it. This is a good practice from a security point of view: Later when we add new features, controllers, and actions, if we forget to define anything about the authorize filter, the default will be to *deny* access. This way we won't make any unauthorized actions by mistake.

Our authorization implementation is now working, but what about the tests? Running functional tests will cause a lot of errors. This is because the tests are also now running through the authorize filter, which is failing since there's no login code in our tests.

To fix this, let's first add a test helper method, which we can use whenever we want to log in from the tests. There is a predefined place for these kinds of global test helper methods in Rails, in test/test_helper.rb:

    def login_as(user)
      session[:user_id] = user.id
    end

Now we can call this method from our tests. We can do it by just adding the following line in the setup block of both test/functionals/books_controller_test.rb and test/functionals/reservations_controller_test.rb:

    login_as(Factory(:user)) 
    
# Reservation Refactoring

Finally, we'll want to refactor our Reservation model, so that instead of being for some email address, it will belong to a specific User in our database. First, let's update the database schema so that it supports this, by creating a new migration:

    rails generate migration make_reservations_belong_to_users
    
Open the new migration file and change the contents thusly:

    class MakeReservationsBelongToUsers < ActiveRecord::Migration

      def change
        change_table :reservations do |t|
          t.references :user
          t.remove     :email
        end
      end

    end
    
Then run the migrations to apply the change:

    rake db:migrate
    
# Solution for Exercise 2: Reservation Refactoring

From reservation factory, remove the email field and add:

    f.association :user

In reservation unit tests, replace the email presence test to user presence test and remove email format test.

In the Reservation model, make it so that reservation belongs_to the User model. Also, change the validation rules, so that we're not validating anything about emails, only that a user is present.

Reservations are going to be done by just clicking a button - the form with the email field is no longer needed. This means we can remove any functional tests that are for the new action. Also, we will not give the email as a parameter. We will make the reservation for the user in the session instead. This means the create action will not actually take _any_ arguments apart from the book id. We also won't need he "create reservation with invalid parameters" test now.

In the controllers and views, the new action can be removed - we no longer need it. Also, we can remove all of its view templates. In the create action, we should not take anything from params, but instead initialize the reservation with the current_user.

In app/views/books/_reservation_links.html.erb, the "Reserve" link now directly points to the create action:

       link_to "Reserve", book_reservations_path(book), class: 'btn', remote: true, method: :post
 
In app/views/books/_reservation_status.html.erb, we should change the label that show the email address of the reserver to read it from the reservation user, instead of directly from the email attribute.
     
We should show the "Free" link in app/views/books/_reservation_links.html.erb only if the current reservation is actually for the same user as the one who's logged in:
      
      <% if reservation.user == current_user %>
         ...
       <% end %>

We also need to check someone doesn't bypass this check by invoking the action directly: We also need to check this in the free action. Add a test first, to test/functionals/reservations_controller_test.rb:

   test "free someone else's reservation" do
     login_as Factory(:user)
     put :free, book_id: @reserved_book.id, id: @reservation.id
     assert_response :redirect
     assert_redirected_to book_path(@reserved_book)
     assert @reserved_book.reservation
   end

Also note that in the setup block, for the other tests to pass, we need to use the same user for the reservation as we use for logging in.

Then, restrict the free action by changing the way we find the reservation from the database:

     @book.reservations.where(id: params[:id], user_id: current_user.id).first

There are many ways to achieve this last part of course - for example, by checking the user_id in Ruby instead of the database.
