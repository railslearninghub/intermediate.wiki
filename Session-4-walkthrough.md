# Setting up the models

We're going to generate two new models: One for the tags, and one for the association model "taggings":

    rails g model Tag name:string
    rails g model Tagging tag_id:integer book_id:integer
    
We want the tag name to be present and unique, so let's set up the factory and unit tests for that:

In test/factories/tags.rb

    sequence :name do |i|
      "tag_#{i}"
    end

    factory :tag do
      name
    end
    
In test/factories/taggings.rb

    factory :tagging do
      tag
      book
    end

In test/unit/tag_test.rb:

    context 'tag instance' do
  
      subject { Factory(:tag) }
 
      should validate_presence_of   :name
      should validate_uniqueness_of :name
  
    end

And let's also add the actual validation rules, in app/models/tag.rb:

    validates :name, presence: true, uniqueness: true

Finally, let's set up all the associations we're going to need. 

A Tagging belongs to both a Tag and a Book. In app/models/tagging.rb:

    belongs_to :book
    belongs_to :tag
    
A Tag has many taggings. It also has many books through those taggings:

    has_many :taggings
    has_many :books, through: :taggings

A book also has many taggings, and many tags through those taggings:

    has_many :taggings
    has_many :tags, through: :taggings

# Trying it out in the console

Our models are now fully set up, and we can see how we can work it them by firing up the Rails console.
Create at least one book first unless there already is one in your database.

    b = Book.first
    b.tags.create(name: 'novel') # Creates a tag and a tagging
    
    b.taggings                   # Returns all the taggings of the book
    b.tags                       # Returns all tags of the book through the taggins

    t = Tag.first
    t.taggings                   # Returns all the taggings of the tag
    t.books                      # Returns all the books of the tag through the taggings 

    Tag.all                      # Returns all the tags in the database

# Reusing existing tags

When we are tagging a book, there are two constraints we want to hold:

1. A book can be tagged with one tag only once
2. If a tag with the name already exists, we want to reuse that existing tag instance, and only create a new tagging for it

We can enforce the first constraint in the Tagging model, but let's first implement the following test to check that, in test/unit/tagging_test.rb:

    context "tagging instance" do
  
      setup do
        @tagging = Factory(:tagging)
      end
  
      should "not be able to add a second tagging for the same tag and book" do
        new_tagging = Tagging.new(tag: @tagging.tag, book: @tagging.book)
    
        assert !new_tagging.valid?
      end
  
    end

In app/models/tagging.rb:

    validates :tag_id, :uniqueness => { :scope => :book_id }


The second constraint is easiest to implement in a specialized method in the Book model, which we can use to tag books. Let's specify that with a couple of unit tests. In test/unit/book_test.rb:

    context 'tagging' do
  
      setup do
        @book = Factory(:book)
    
        @existing_untagged_tag = Factory(:tag)
    
        @tagged_tag = Factory(:tag)
        @book.tags << @tagged_tag
      end
  
      should "tag with a completely new tag" do
        tag = @book.tag_with("some new tag")
    
        assert tag
        assert tag.persisted?
        assert @book.tags.include?(tag)
      end
  
      should "tag with a tag that already exists but not for this book" do
        tag = @book.tag_with(@existing_untagged_tag.name)
    
        assert tag
        assert_equal @existing_untagged_tag, tag
      end
  
      should "not tag with a tag that already exists, and return false" do
        tag = @book.tag_with(@tagged_tag.name)
    
        assert !tag
      end
  
    end

Now we're ready to implement such a method. It takes a String, and tries to find a tag with a name that matches that string. If one doesn't exist, it creates it. If one does exist, it adds a tagging for it unless it already exists. The method returns the tag only if a tagging was added.

In app/models/book.rb

    def tag_with(tag_name)
      if tags.where(name: tag_name).empty?
        tag = Tag.find_or_create_by_name(tag_name)
        tags << tag
        tag
      else
        nil
      end
    end


# Showing tags on the book page

Let's modify the book page, so that it also shows the tags for a book. But first, let's make some more space to organize the layout in two columns, so that all the reservation related stuff is on the right hand side, and the book info itself on the left-hand side:

    <div class="row">
      <div class="span7">
        <p>
        	by <%= @book.authors %>
        </p>

        <p>
        	ISBN: <%= @book.isbn %>
        </p>

        <p>
        	<%= @book.description %>
        </p>

        <%= link_to "Edit", edit_book_path(@book), class: 'btn' %>
        <%= link_to "Delete", book_path, method: :delete, class: 'btn btn-danger', confirm: 'Are you sure?' %>
      </div>
      
      <div class="span4 well reservation-box">
        <h2>Reservation</h2>
        <div id="reservation-status">
          <%= render partial: "reservation_status", locals: {reservation: @book_reservation} %>
        </div>
        <span id="reservation-links">
          <%= render partial: "reservation_links", locals: {book: @book, reservation: @book_reservation} %>
        </span>
      </div>
    </div>

A good place for the tags might be below the ISBN and above the description. So let's add a div there, and then a nested span into which we'll render the tag collection:

    <div id="taggings-container">
      Tags:
      <span id="taggings">
        <%= render @book.tags %>
      </span>
    </div>

The render call will expect there to be a partial app/views/tags/_tag.html.erb, so let's add one:

    <span class="label label-info">
      <%= tag.name %>
    </span>

We should be seeing some tags now (if you added some from the Rails console before). Looks kind of crowded, though. Let's also add some vertical spacing in app/assets/stylesheets/books.css.scss

    #taggings-container {
      margin: 15px 0;
    }

# Showing books tagged with a specific tag

We not only want to see all tags a book has been tagged with, but we also want to see all the books some tag has been used for. A natural place for this would bee the show page of a tag. That means tags need a controller:

    rails g controller tags
    
As well as a resourceful route, in config/routes.rb:

    resources :tags

Let's make the tags on the book page links to each tag's own page - change the contents of app/views/tags/_tag.html.erb to:

    <%= link_to tag_path(tag) do %>
      <span class="label label-info"><%= tag.name %></span>
    <% end %>

The tag show action won't do much - it will just load the tag by id - but we should test it all the same. When doing that, we can also cover something about Shoulda that we didn't cover last week: That it actually does provide some helper methods for functional tests as well. 

In test/functional/tags_controller_test.rb

    context "showing a tag" do    
    
      setup do
        @tag = Factory(:tag)
        login_as(Factory(:user))
        get :show, id: @tag.id
      end
    
      should respond_with(:success)
      should assign_to(:tag).with { @tag }    

    end

So we execute the actual action in the setup block, and then just assert some things about the results after it.

So the action implementation is very simple, in app/controllers/tags_controller.rb:

    def show
      @tag = Tag.find(params[:id])
    end
    
In the view, we'd like to list the books that have been tagged with the tag. This is a good opportunity for applying DRY: We already have some view code for listing books on the books index page - and we have a partial for it as well, in app/views/books/_list.html.erb.

We need to make one change to the partial, though: We should change it to use a local variable "books" instead of the field "@books":

    <% if books.size > 0 %>
      <dl>
        <% books.each do |book| %>
          <dt><%= link_to book.title, book_path(book) %></dt>
          <dd><%= book.authors %></dd>
        <% end %>
      </dl>
    <% else %>
      <h2>Sorry, we haven't found any books!</h2>
    <% end %>

Then we can just change the book index page to pass the local this partial, in app/views/books/index.html.erb:

    <%= render partial: 'list', locals: {books: @books} %>

Since we're also rendering this partial as a response to the Ajax search request, we need to pass the locals in there as well, in books#search:

    render partial: 'list', locals: {books: @books}

Now we can include the same partial on the tag page, so let's set the contents of app/views/tags/show.html.erb to:

    <h1>Books tagged with <%= @tag.name %></h1>

    <%= render partial: 'books/list', locals: {books: @tag.books} %>


# Tagging books

So now we can see the tags on the book pages and also have a way to show tagged books for each tag. But we still can't tag a book!

The natural place for this would be on the book page. Where the tags are listed, we could also have some kind of link for creating a new tag. We also don't want to leave the page to do that, so we're going to need to employ some JavaScript and Ajax here.

Let's first add a little link next to the tags, which the user can click to add a new tag. We'll make this link point to nowhere, since it's only going to execute some JavaScript.

In app/views/books/show.html.erb, inside the #taggings-container div, add:

    <a href="#" id="new-tag-link">
      <i class="icon-plus"></i>
      New tag
    </a>
    
In app/assets/javascripts/tags.js, let's also add a click handler for this link, and add some logging there to see that it's being called

    $(function() {
  
      $(document).on('click', '#new-tag-link', function() {
        console.log('New tag clicked');
        return false;
      });

    });

By returning false from the click handler, we're indicating to jQuery that we want to prevent the default click behavior, since we've already taken care of whatever should happen when the link is clicked.

You might notice there's something a bit off here: When we click the link, the logging statement does show, but there seems to be some page updating also going on. This is pjax doing it's thing - if you recall, pjax is listening to all links and making pjax calls from them. The pjax listener has been attached to the document before our listener, so our "preventing the default behavior" is not preventing pjax from grabbing the event.

Fortunately, we can explicitly tell pjax to not do anything with this link, by adding a special attribute to it:

    <a href="#" id="new-tag-link" data-skip-pjax>

Now we have the log statement - and nothing else going on.

So what do we want to happen when that link is clicked. Well, we probably want to show a text field, into which the user can type a tag. And when they press enter, we want that tagging to happen. But where do we want to POST that field. We're tagging a book - so there should really be a *nested* tag resource in books, in addition to the top level resource we already have. So let's just add that to config/routes.rb, inside the resources :books block:

    resources :tags

This is just going to use the TagsController we already have, so we don't have to generate a new controller.

Let's add a little form with a text field below the link. The form will post to our nested tag resource, using Ajax and requesting JSON data back. The text field will be initially hidden. In app/views/books/show.html.erb, below our "New tag" link:

    <%= form_tag book_tags_path(@book), id: 'new-tag-form', remote: true, data: {type: :json} do %>
      <%= text_field_tag :name, "", id: 'new-tag-name', placeholder: 'Enter tag name', style: 'display: none;' %>
    <% end %>
    
Let's also add a little bit of CSS for the form, so that it doesn't flow to a new line on the page, in app/assets/stylesheets/tags.css.scss:

    #new-tag-form {
      display: inline-block;
    }

Now let's update our click handler in JavaScript, where we previously just had the logging statement, to *hide* the new tag link, and to *show* and *set focus* to the text field. In app/assets/javascripts/tags.js

    $(document).on('click', '#new-tag-link', function() {
      $('#new-tag-link').hide();
      $('#new-tag-name').show().focus();
      return false;
    });

OK, we can show the form, and also post it, but we're not handling the actual tagging yet - there's no create action in TagsController. Let's add it, by first opening up the functional test in test/functional/tags_controller_test.rb, and specifying how it should behave:

    context "tagging a book" do
  
      setup do
        @book = Factory(:book)
        login_as(Factory(:user))
    
        post :create, book_id: @book.id, name: 'my_new_tag', format: :json
      end
  
      should respond_with(:success)
      should respond_with_content_type(:json)
  
      should "tag the book" do
        assert @book.tags.map { |tag| tag.name }.include?("my_new_tag")
      end
  
    end

We're interested in calling the action with JSON format, and we're also checking that it can respond to it. We're also checking that the action actually tags the book, by going through the books tags and seeing that they include a tag with the same name we were using in the action.

The action implementation is actually quite simple, since we already added the tag_with method to Book, which takes care of most of the work:

    def create
      @book = Book.find(params[:book_id])
      tag = @book.tag_with(params[:name])
      respond_to do |format|
        format.json { render json: tag }
      end
    end

Recall that tag_with returns nil when the book was already tagged, so the JSON response will just be a JSON null.

Finally, we need to handle this JSON response back in our JavaScript somehow. We can tap onto the form's ajax:success event, and handle the response there. If the response contains a tag, we should add it to the book's tag listing. If it doesn't, we should not. We should also hide and clear the new tag name field, and make the new tag link visible again:

    $(document).on('ajax:success', '#new-tag-form', function(event, data) {
      if (data) {
        var tagHtml = $('<a href="/tags/'+data.id+'"><span class="label label-info">'+data.name+'</span>')
        tagHtml.appendTo('#taggings');
      }
      $('#new-tag-name').hide().val('');
      $('#new-tag-link').show();
    });

Notice how we're employing a new kind of use for the jQuery $ function, if we give it a string of HTML, it will construct those HTML elements, and then we can call the appendTo function on them to *append* them at the end of some existing element.

And now we're done with tagging - we can tag books and have the tags show right on the book page - and if we're trying to tag with something the book is already tagged with, it just hides the form again.

# Using Web Services: Adding Books via The Google Books API

Entering book information in the system is boring. The Internet is already full of information about books, so we might just as well make use of it.

The Google Books API is just what we need, just by typing in an ISBN, it can return to us the full details of a book in JSON. For example, the "Agile Web Development with Rails" book can be fetched with: 

    curl https://www.googleapis.com/books/v1/volumes?q=ISBN9781934356548

We should make some kind of a client for the Google Books API, so that we don't need to do any HTTP requests from our models or controllers. This is exactly the kind of code that belongs to the lib directory (just like the IsbnValidator in the beginning of the basic course).

Let's add a class there, in a file called lib/google_books_client.rb:

    class GoogleBooksClient

    end

So what should it do? Well, it should be able to return us a book from the Google API that matches a given ISBN. 

## ISBN Normalization

The ISBN that the API takes is a bit different from the format we are using, so first of all the client should be able to normalize those kinds of ISBNs to a format the Google Books API can understand. Let's test drive that.

Add a unit test file to test/unit/google_books_client_test.rb:

    require 'test_helper'

    class GoogleBooksClientTest < ActiveSupport::TestCase

      context "ISBN normalization" do
    
      end
  
    end

The first thing to do in ISBN normalization is to prefix all ISBNs with the string "ISBN". Let's also make sure we *don't* prefix them, if they happen to already be prefixed:

    should "prefix with ISBN" do
      assert_equal "ISBN1234", GoogleBooksClient.normalize_isbn("1234")
    end

    should "not prefix with ISBN if already prefixed" do
      assert_equal "ISBN5678", GoogleBooksClient.normalize_isbn("ISBN5678")
    end
    
So we're assuming there's a class method in GoogleBooksClient, which does the normalization. Let's make the tests pass, in lib/google_books_client.rb:

    def self.normalize_isbn(isbn)
      if isbn =~ /^ISBN.*/
        return isbn
      else
        return "ISBN#{isbn}"
      end
    end
    
A second thing we must do to normalize is to remove all dashes and whitespace - which we accept as part of an ISBN, but the Google Books API does not want to see. So let's add a third test for that:

    should "remove dashes and whitespace" do
      assert_equal "ISBN1234", GoogleBooksClient.normalize_isbn("12-3 4")
    end
    
And then make it pass, ending up with a normalization method like this:

    def self.normalize_isbn(isbn)
      isbn = isbn.gsub(/ |-/, "")
      if isbn =~ /^ISBN.*/
        return isbn
      else
        return "ISBN#{isbn}"
      end
    end

## Parsing The JSON

We would like the client to be able to parse the kind of JSON the Google Books API returns. To unit test this fact, we'll need to do some extra work, because we don't want our unit tests to actually execute HTTP requests to google. We'll need to add *test fixtures* for them, basically by saving some JSON files locally, which include the contents of a response from google.

Let's add a directory for Google books fixtures, and then fetch into it a couple of JSON responses: One for the "Agile Web Development with Rails" book, and one for a response that matches no books:

    mkdir -p test/google_books_fixtures/
    curl https://www.googleapis.com/books/v1/volumes?q=ISBN9781934356548 -o test/google_books_fixtures/agile_web_development_with_rails.json
    curl https://www.googleapis.com/books/v1/volumes?q=ISBN1233249823748923492347239842374 -o test/google_books_fixtures/no_results.json
    
And then, let's make some tests for this, in test/unit/google_books_client_test.rb:

    context "parsing" do
  
      setup do
        @no_results_json = IO.read("#{Rails.root}/test/google_books_fixtures/no_results.json")
        @rails_json = IO.read("#{Rails.root}/test/google_books_fixtures/agile_web_development_with_rails.json")
      end
  
      should "return nil when the response contains no results" do
        book = GoogleBooksClient.parse(@no_results_json)
    
        assert_nil book
      end
  
      should "return the first Book in the response" do
        book = GoogleBooksClient.parse(@rails_json)
    
        assert       book
        assert_equal "Agile Web Development with Rails", book.title
        assert_match  /Rails/, book.description
        assert_equal "Sam Ruby, Dave Thomas, David Heinemeier Hansson, Leon Breedt", book.authors
        assert_equal "1934356549", book.isbn
      end
  
    end

Some things to notice about these tests:
* We're reading the fixtures in with the IO.read method, which takes a filename and returns the contents of that file as a String
* We're expecting the client to return nil when there are no results
* We're expecting the client to return a Book instance when there are results. If there are multiple results, the first one should be used.
* We're using a new kind of assertion, "assert_match", which takes a regex and tests that against a string. We don't really need to check that the description field exactly matches the long description in the JSON, just that it contains some kind of value that looks right
* The JSON contains the authors as an array, but we're expecting our client to join them into a single string.
* The JSON contains multiple ISBNs, but we're expecting the client to just grab the first one.

Now let's implement the parse method, based on the shape of the JSON, so that our tests pass:

    def self.parse(response)
      result = ActiveSupport::JSON.decode(response)
      if result["totalItems"] > 0
        item = result["items"].first
        volume_info = item["volumeInfo"]
        return Book.new(title: volume_info["title"],
                        description: volume_info["description"],
                        authors: volume_info["authors"].join(", "),
                        isbn: volume_info["industryIdentifiers"][0]["identifier"])
      else
        return nil
      end
    end

## Executing The HTTP Request

Now all we have to do is to actually make the API call. :)

The Ruby standard library has a built-in HTTP client that we can use, called Net::HTTP. There are also some more high level client gems (there may even be a Google Books API wrapper or two), but it's good to get to know the basics on this course, so we'll just use the standard library.

There are many ways to use Net::HTTP, and we're just going to use one of them today. If you want to look at some of the other ways, there are good examples in the Ruby standard library documentation.

First of all, we need to require the Net::HTTP library at the top of lib/google_books_client.rb:

    require 'net/http'
    
Next, let's add a class method called fetch, which takes a (normalized) ISBN, and actually performs the HTTP request. The first thing to do is to establish the underlying TCP connection for making HTTP requests. Net::HTTP has a class method called start, which does that, and also takes a block. It will keep the connection open while executing that block, and then automatically close it. 

In lib/google_books_client.rb:

    def self.fetch(isbn)
      Net::HTTP.start('www.googleapis.com', 443, use_ssl: true) do |http|

      end
    end

So, we're giving Net::HTTP the host name and the port (the default https port) of the Google API, and also telling it to use a secure connection (Google uses https for the APIs).

The next thing we need is a HTTP request for the book fetch:

    def self.fetch(isbn)
      Net::HTTP.start('www.googleapis.com', 443, use_ssl: true) do |http|
        request = Net::HTTP::Get.new("/books/v1/volumes?q=#{isbn}")
      end
    end
    
We're giving the Get constructor the path and query string to the API (we already gave the host name when we opened the block). Finally we just need to execute that request and read in its response body:

    def self.fetch(isbn)
      Net::HTTP.start('www.googleapis.com', 443, use_ssl: true) do |http|
        request = Net::HTTP::Get.new("/books/v1/volumes?q=#{isbn}")
        http.request(request).body
      end
    end

The "request" method in http takes a Net::HTTP::Get, executes it, and returns a Net::HTTPResponse object. That object has a method called "body" which returns the response body as a String. That String we just return from the method.

So let's finally pull all of these methods together in a method called "get", which normalizes the ISBN, executes the fetch, and then parses the response:

    def self.get(isbn)
      parse(fetch(normalize_isbn(isbn)))
    end

Notice that the way we designed this class is so that we were able to unit test some of the interesting parts - ISBN normalization and result parsing - in isolation, without having to actually touch the network.

Now we have a client for the Google Books API!

## Integrating to the UI

On the "new book" page, we're going to add a little form where the user can just type in an ISBN and have the application fetch the rest of the book data from Google. We can implement this to that the form just makes a GET request to the "new" action again, so that it also has an "isbn" parameter. In the new action we will then check if the isbn param is present, and try to prepopulate the book with that if it is.

In app/views/books/new.html.erb before the form partial:

    <div class="well">
      <h3>Find by ISBN</h3>

      <%= form_tag new_book_path, method: :get, class: 'form-horizontal' do %>
        <fieldset>
          <div class='control-group'>
            <label class='control-label' for="isbn">ISBN:</label>
            <div class='controls'>
              <%= text_field_tag :isbn %>
            </div>
          </fieldset>
          <fieldset>
            <div class='controls'>
              <%= submit_tag "Find", class: 'btn-primary' %>
            </div>
        </fieldset>
      <% end %>
    </div>

And then the action implementation in books#new, it just calls our Google client, and sets an error to flash if it doesn't find anything.

We want to unit test this as well, but we don't want to make the HTTP call in our tests! How can we prevent that from happening?

This is where mocking comes in. We discussed last week that mocking and stubbing are about replacing some of the code with "fake" implementations for testing purposes. Our current situation fits this perfectly: We want to check that our action is calling the API client, but we don't *actually* want to call it.

So let's install the Mocha gem, which is a nice little Ruby library for doing mocking and stubbing. In Gemfile, to the test group, add:

    gem 'mocha', :require => false
    
Mocha and Rails 3 have some issues with the loading order, hence the :require => false directive, which permits bundler from requiring the library. We require it in test/test_helper.rb instead. Just after the line that requires "rails/test_help", add:

    require "mocha"
    
Now we're ready to add some unit tests to test/functional/books_controller_test.rb, which use Mocha:

    test "new book with ISBN" do
      book_from_google = Book.new
      GoogleBooksClient.expects(:get).with("1234").returns(book_from_google)
  
      get :new, isbn: "1234"
  
      assert_response :success
      assert assigns(:book)
      assert_equal book_from_google, assigns(:book)
    end

    test "new book with ISBN when not found" do
      GoogleBooksClient.expects(:get).with("1234").returns(nil)
  
      get :new, isbn: "1234"
  
      assert_response :success
      assert assigns(:book)
      assert flash[:error]
    end

So we're calling a method called "expects" from the *GoogleBooksClient class*. Mocha adds this method to all Ruby classes and objects. What it does is, for the duration of the test, replaces the original method with a fake substitute. We can also have it return a specific value, which is how we can test how BooksController now behaves when it gets different results from the API client.

Finally, we are ready to implement the action in app/controllers/books_controller.rb:

    def new
      if params[:isbn]
        @book = GoogleBooksClient.get(params[:isbn])
        unless @book
          flash[:error] = "No book found by that ISBN"
          @book = Book.new
        end
      else
        @book = Book.new
      end
    end
    
And now we have everything wrapped together!

# Answer to exercise: Book covers

First of all, let's add a migration for the cover image url to the books table:

    rails g migration add_cover_url_to_books cover_url:string
    
And then migrate the database:

    rake db:migrate
    
If we look at the example JSON we have, we see an "imageLinks" key, with a nested "thumbnail" key, whose contents look like what we want. Let's update our Google client test to check that we actually grab it. We can do it by adding a single check to the "return the first book in the response" test case in test/unit/google_books_client_test.rb:

    assert_match /http/, book.cover_url

Then let's add a line to the parse method in GoogleBooksClient to grab that URL:

    image_links = volume_info["imageLinks"] || {}
    return Book.new(title: volume_info["title"],
                    description: volume_info["description"],
                    authors: volume_info["authors"].join(", "),
                    isbn: volume_info["industryIdentifiers"][0]["identifier"],
                    cover_url: image_links["thumbnail"])

The "|| {}" part is future-proofing: If we ever get a book result that doesn't have the imageLinks key at all, we won't get an error from trying to do a hash lookup from a non-existing hash.

Next let's also have the cover URL field in the book form, app/views/books/_form.html.erb:

    <fieldset>
      <div class='control-group'>
        <label class='control-label' for="description">Cover URL</label>
        <div class='controls'>
          <%= f.text_field :cover_url %>
        </div>
    </fieldset>

And finally, we'll want to show the cover on the book page, if there is one. Let's put it next to the authors, ISBN, and tags. In app/views/books/show.html.erb, just below the opening span7, add this structure:

    <div class="row">
      <div class="span2">
        <%= image_tag(@book.cover_url) if @book.cover_url %>
      </div>
      <div class="span5">
         <!-- Move authors, ISBN, and tags here -->
      </div>
    </div>
    
And we've got covers!

# Resources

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
