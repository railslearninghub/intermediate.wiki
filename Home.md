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



