# Anatomy of a page object.
This page is to help guide the creation of well-formed and useful page objects. 

# Class Dependencies
Include Gridium and subclass from Page

```
include Gridium
class SignupPage < Page
end
```

# Subcomponents
Make page objects to represent reusable pieces of the site (nav, footer, etc)

Make page objects to represent a unique yet large piece of another page object

Expose subcomponents via attr_accessor

```
include Gridium

class SignupPage < Page

attr_accessor :footer, :occupation_form, :payment_form, :newsletter_matrix

  def initialize
    @footer = Footer.new
    #our signup process is very arduous
    #so it's broken into more manageable pieces
    @occupation_form = OccupationForm.new
    @payment_form = PaymentForm.new
    @newsletter_matrix = NewsletterMatrix.new
  end

end
```

# Element Instance Variables

When possible, instantiate Gridium Element instance variables in the initialize method.
Use good judgment when choosing id/xpath/css, etc.

```
include Gridium

class LoginPage < Page

  def initialize
    @username_field = Element.new("User name field", :xpath, "//input[@role='user']"   
    @password_field = Element.new("Password field", :xpath, "//input[@role='pass']"   
    @login_button = Element.new("Login Button", :xpath, "//button[@role='loginButton']"   
  end

end
```

## When to think about asking for custom attributes.
1. When an element can only be located using xpath.

    ```"//div[contains(text(),'$40 /mo')"```

1. When an element can only be located with a css/xpath selector with 4 or more tags.

    ```"div[class*='content'] div[class*='pricing'] span div"```




# Entry Points
When representing pages that are entry points (login, signup, etc) provide a class method to visit the page

```
include Gridium

class SignupPage < Page

  def self.url
    ENV['MY_CONTEXT_SENSITIVE_URL']
  end

  def visit
    Log.debug("[SignupPage] Now navigating directly to #{self.class.url}")
    Driver.visit self.class.url
    self.class.new
  end

end
```

# Class Constants
Use class constants for values that are stateless and reused

```
include Gridium

class SignupPage < Page

  EULA_PREFIX = "[role=\"content\"]"

  def initialize
    @eula_show_less = Element.new("show less", :css, "#{EULA_PREFIX} [action=\"less\"]")
    @eula_show_more = Element.new("show more", :css, "#{EULA_PREFIX} [action=\"more\"]")
  end

end
```

# Page Validation
A page object should fail fast when it is not representing the page in the browser (404 pages, etc)
```
include Gridium

class SignupPage < Page

  PAGE_NAME = "/signup"

  def initialize
    @wait = Selenium::WebDriver::Wait.new :timeout => Gridium.config.page_load_timeout
    @wait.until {Driver.current_url.end_with? PAGE_NAME}
  end

end
```

# Return self, self.class.new, or a value from the page
Page objects should offer a [fluent interface](https://en.wikipedia.org/wiki/Fluent_interface)

When the page is not updated, return self
When the page is updated, return self.class.new (to leverage page validation in initialize method)
When the page is retrieving a value, return the value

```
include Gridium

class SignupPage < Page
  
  EULA_PREFIX = "[role=\"content\"]"

  def initialize
    @eula = Element.new("the end user license agreement", :css, EULA_PREFIX)
    @eula_show_more = Element.new("show more", :css, "#{EULA_PREFIX} [action=\"more\"]")
    @eula_accept_button = Element.new("accept the eula", :css, "#{EULA_PREFIX} [action=\"accept\"]")
  end

  def get_eula
    @eula.text
  end

  def show_more_eula
    @eula_show_more.click
    self
  end
  
  def accept_eula
    @eula_accept_button.click
    self.class.new
  end

end
```

# Method Organization
Organize methods into three groups. This helps anyone using the page object quickly find the interaction required for their test.
## values from the page
These return the values that tests will assert against.
## compound interactions
These are methods that perform a chain of basic interactions to perform a common scenario
## basic interactions
These are methods that perform the simplest interactions from which to perform any scenario

```
include Gridium

class SignupPage < Page
  

  def initialize
    @eula = Element.new("show less", :css, EULA_PREFIX)
    @eula_show_more = Element.new("show less", :css, "#{EULA_PREFIX} [action=\"more\"]")
    @eula_accept_button = Element.new("show less", :css, "#{EULA_PREFIX} [action=\"accept\"]")
  end

  ### Values from the page

  def get_username_error
    @username_error.text
  end
 
  def get_password_error
    @password_error.text
  end

  ### Compound interactions

  def signup(username, password, email)
    input_username(username)
    input_password(password)
    input_confirm_password(email)
    accept_eula
    SuccessPage.new
  end

  ### basic interactions
  
  def input_username(username)
    @username.send_keys(username)
    self
  end

  def input_password(password)
    @password.send_keys(password)
    self
  end

  def accept_eula
    @uela_show_more.click
    @eula_accept.wait_until.visible.click
    self
  end

end

```

