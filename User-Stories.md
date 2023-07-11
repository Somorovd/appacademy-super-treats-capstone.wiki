# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, phone, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email or phone and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page. 
      * So that I can easily log out to keep my information secure.

## Businesses

### Creating Businesses

* As a logged in user, I want to register my business and start sales.
  * While on any page of the site:
    * I can access the "Add your business" link on the sidebar and be redirected to the new business form.
      * So that I can expand my business.

### Updating Businesses

* As a logged in business owner, I want to update the information about my business.
  * While on my business page:
    * I can press the edit business button and be redirected to a pre-populated edit business form.
      * So that I can stay up to date with the latest details.

### Deleting Businesses

* As a logged in business owner, I want to remove my business from the SuperTreats site.
  * While on my business page:
    * I can press the delete button and confirm my decision.
      * So that I can cut my losses if business is not profitable.

### Viewing Businesses

* As an authorized or unauthorized user, I can browse businesses that are offering food.
  * While on the main browsing page:
    * I can see a list of all businesses.
      * So that I can better explore my options and find new things.
  * After typing in the search bar:
    * Only businesses whose name matches or that have food matching the typed string will be displayed.
      * So that I only see the businesses that interest me.

## Items

### Creating Items

* As a logged in business owner, I can add items to my menu.
  * While on my business details page, items tab:
    * I can add new items that my business offers.
      * To provide a wider selection that will interest new customers.

### Updating Items

* As a logged in business owner, I can edit items in my menu.
  * While on my business details page, items tab:
    * I can update items that my business offers.
      * To keep customers up to date on our menu.

### Deleting Items

* As a logged in business owner, I can remove items from my menu.
  * While on my business details page, items tab:
    * I can delete items that my business offers.
      * To remove items that are no longer available or unpopular.

### Viewing Items

* As an authorized or unauthorized user, I can see what items a business is offering.
  * After clicking on the business on the main browsing page:
    * I can see a list of all items that a business has to offer.
      * So that I can better explore my options and find new things. 

## Cart

### Creating Carts

* As an authorized or unauthorized user, I can create carts.
  * When I click on an add to cart icon on an item when I have no cart:
    * A new cart will be created containing the item I added to it.
      * So that I can see what I have selected and save my choices for the future.
  * When I click on an add to cart icon on an item when I have a cart from a different business:
    * A new cart will be created containing the item I added to it, separate from my other carts.
      * So that I can keep my orders organized for myself and whoever will pickup my orders.
    
### Updating Carts

* As an authorized or unauthorized user, I can edit my carts.
  * While viewing my cart:
    * I can update item quantities or remove items.
      * So that changing my mind is simple and straightforward.

### Deleting Carts

* As an authorized or unauthorized user, I can delete my carts.
  * While viewing my cart:
    * I can clear the whole cart and delete it.
      * So that I can remove carts for businesses I am no longer interested in ordering from.

### Viewing Carts

* As an authorized or unauthorized user, I can view my different carts and their contents.
  * From any page I can click the cart icon:
    * To view the carts sidebar that displays my carts and items.
      * To easily keep track of what I am preparing to order.
* As an unauthorized or unregistered user who logs in, I can view the carts I prepared before logging in.
  * After logging in: 
    * The carts icon still shows the carts I had before logging in.
      * So that I do not need to start over before placing my order.

## Categories

### Creating Categories

* As a logged in business owner, I can add categories to my menu.
  * While on my business details page, categories tab:
    * I can add new categories of food that my business offers.
      * To keep my menus organized and help users find what they are looking for.

### Updating Categories

* As a logged in business owner, I can edit categories in my menu.
  * While on my business details page, categories tab:
    * I can update categories that my business offers.
      * To keep customers up to date on our menu.

### Deleting Categories

* As a logged in business owner, I can remove categories from my menu.
  * While on my business details page, categories tab:
    * I can delete categories that my business offers.
      * To remove categories that are no longer available or unpopular.

### Viewing Categories

* As an authorized or unauthorized user, I can see what items a business is offering.
  * After clicking on the business on the main browsing page:
    * I can see a list of all items that a business has to offer.
      * So that I can better explore my options and find new things.