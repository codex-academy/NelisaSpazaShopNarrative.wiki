# Product Backlog
## Features and Stories for Nelisa's Spaza Shop

###Feature: Nelisa wants to know what to order in bulk
Stories:
* [Nelisa wants to see the most popular product](https://github.com/codex-academy/codeX_ReleaseOneNarrative/wiki/Nel01-Nelisa-wants-to-see-the-most-popular-product)
* [Nelisa wants to see the most popular category](https://github.com/codex-academy/codeX_ReleaseOneNarrative/wiki/Nel02-Nelisa-wants-to-see-the-most-popular-category)
* [Nelisa wants to see the least popular product & category ](https://github.com/codex-academy/codeX_ReleaseOneNarrative/wiki/Nel03-Nelisa-wants-to-see-the-least-popular-product-&-category)
 
Hint: You will need to capture the sales data in order to do these stories

### Feature: Nelisa wants to find out what is profitable
Stories:
* [Nelisa wants to see the earnings per category & product](https://github.com/codex-academy/codeX_ReleaseOneNarrative/wiki/Nel04-Nelisa-wants-to-see-the-earnings-per-category-&-product)
* [Nelisa wants to see the most profitable product & category](https://github.com/codex-academy/codeX_ReleaseOneNarrative/wiki/Nel05-Nelisa-wants-to-see-the-most-profitable-product-&-category)

### Feature: Xolani wants to find out trends over time
Story:
* [Xolani wants to see the most regular sales](https://github.com/codex-academy/codeX_ReleaseOneNarrative/wiki/Nel06-Xolani-wants-to-see-the-most-regular-sales) 
 
Hint: You will need to capture the purchase data in order to calculate stock levels.

---

### Feature: Xolani wants to know the sales trends per day and week.
Now that he knows the most regular sales, Xolani realises that he also needs to see what the average sales are.

Stories:
* Xolani wants to see the average total sales per day & week
* Xolani wants to see the average sales per day & week per category & product
* Xolani wants to see the stock levels going down the fastest & slowest
Which days are the most profitable?

### Feature: Nelisa wants to see her stock info wherever she is

* Nelisa wants to see the average sales figures on a web page.

### Feature: Xolani would like to have standard orders to simplify his admin
Now that we know what we should be ordering, Xolani think it would be great to have standard orders. For this we need to know which supplier we purchase each item from.

Stories:
* Which supplier is supplying the most popular product.
* Which supplier is supplying the most profitable product.

### Feature: Nelisa wants to add new products
Nelisa and Xolani are happy with the information they are seeing, but her purchase and sales info is out of date.
Nelisa wants to add new products to her purchase and sales history.

Stories:
* Nelisa wants to add new products
* Nelisa wants to capture new sales data
* Nelisa wants to capture new purchase data
* Nelisa wants to update products, sales and purchase information
* Nelisa wants to delete products, sales and purchase information
 
### Feature: Nelisa wants to limit access to her shop’s data

Now that the system is working so well and Xolani can add products, purchase and sales data to the system, Nelisa is concerned about what different people can do in the system. She wants administrators to be able to add new data and others only to access the reporting functionality in the system.

Stories:
* Nelisa wants administrators to log in before they can use the system
* Nelisa wants two different roles for authorised users - one role for people who can only see sales reports and another role for an administrator that can do everything in the system.
 * After logging in, the site should remember the person’s credentials.

### Feature: Nelisa wants the navigation to be simpler

* Nelisa wants her experience more seamless with less visible screen refreshes.
* Nelisa wants to view the products list screen with a very smooth transition when searching for products by product name or category.

### Feature: Nelisa wants to share a list of products she wants to order from each supplier

Nelisa went to a networking event and spoke to others running a spaza shop system. They already have systems of their own - but they are interested in working together to place their orders in bulk.

Stories:
* Nelisa wants to create a list of products to order from each supplier
* Nelisa wants her lists to be visible to other Spaza shop owners in the network

### Stretch goals
* Add the ability for people to access the system without using screens. (Create an API)
* Single Page App support (SPA)
  * this is all about using client side Handlebars template 
  * potentially paving the way to write Mobile Phone App in JS using javascript
  * one can have SPA apps in the browser as well with the application using data via the API