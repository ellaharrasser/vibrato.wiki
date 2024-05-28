# MVP User Stories

## 1. Users

### Sign Up

* As an unregistered and logged out user, I should be able to sign up to vibrato with a sign up form.
  * When viewing the `/signup` page (or corresponding modal):
    * I should be able to enter my name, email, and password, and be able to upload an optional profile image.
    * I should be logged in upon successfully submitting the form.
  * When entering invalid data on the form:
    * I should be shown the validations that I violated, and have the form automatically repopulate with my valid entries (excluding my password).

### Log In

* As a registered but logged out user, I should be able to log in to vibrato with a log in form.
  * When viewing the `/login` page (or corresponding modal):
    * I should be able to enter my email and password.
    * I should be logged in upon successfully submitting the form.
  * When entering invalid data on the form:
    * I should be shown the validations that I violated, and have the form automatically repopulate with my valid entries (excluding my password).

### Demo User

* As a logged out user, I should be able to easily log in as a demo user to access the site without filling out the sign up or log in forms.
  * When viewing the `/signup` or `/login` pages (or corresponding modals):
    * I should be able to click on a Demo User button to automatically log me in as a demo user.

### Log Out

* As a logged in user, I should be able to log out with a log out button on the navigation bar.
  * While on any page:
    * I should be able to log out of my account and be redirected to the landing page.

## 2. Products

### Viewing Products

* As a logged in _or_ logged out user, I should be able to view all available products.
  * On the `/products` page:
    * I should be shown a selection of products for sale.
    * I should be able to click a product to easily view its product details page.
  * On the `/products/:id` page:
    * I should be shown a more detailed view of the product.
    * I should be able to view the reviews and overall rating a product has.
    * I should be able to add the product to my cart or purchase it directly.
* As a logged in user, I should not see my products that I have listed for sale.
  * On the `/products` page:
    * Products that I have listed for sale should be filtered from the selection.

### Creating Products

* As a logged in user with a shop, I should be able to list new products for sale.
  * On the `/products/new` page:
    * I should be able to create a product with a new product form.
      * If I do not yet have a shop to list a product under, I should be prompted to create one instead.

### Updating Products

* As a logged in user, I should be able to edit my existing product listings.
  * On the `/products/:id` page:
    * I should be able to click on an Edit button to update the product's details.

### Deleting Products

* As a logged in user, I should be able to delete my existing product listings.
  * On the `/products/:id` page:
    * I should be able to click on a Delete button to delete the product listing.
      * I should be shown a confirmation modal with a Delete and Cancel button before deleting the product.

## 3. Shops

### Viewing Shops

* As a logged in _or_ logged out user, I should be able to view the shop of a product.
  * On the `/shops/:id` page:
    * I should be shown a detailed view of the shop and its product listings.

### Creating Shops

* As a logged in user, I should be able to create a new shop.
  * On the `/shops/new` page:
    * I should be able to create a shop with a new shop form.
      * I should be redirected to the new shop's details page upon successfully submitting the form.

### Updating Shops

* As a logged in user, I should be able to edit my shops' details.
  * On the `/shops/:id` page:
    * I should be able to click on an Edit button to update the shop's details.

### Deleting Shops

* As a logged in user, I should be able to delete my shops.
  * On the `/shops/:id` page:
    * I should be able to click on a Delete button to delete the shop.
      * I should be shown a confirmation modal with a Delete and Cancel button before deleting the shop.
      * I should be unable to delete the shop if it has active product listings.

## 4. Shopping Carts (Coming soon...)

## 5. Product Reviews (Coming soon...)