# To Do List
[Return to Project Outline](https://github.com/Jadeosull93/FitForLife/wiki/Project-Outline)
## Research
1. Find previously submitted projects and check level of functionality - [Completed](https://github.com/Jadeosull93/FitForLife/wiki/Done-List#research)


## HTML Design

1. The profile page has both a username and name box but we only show username - think this is ok user would sign up with name and handy for shipping
2. Complete text at the end of the home page near the animated icons. There are three so they should do the following:
* Plans should go to the plans page or go to the detail page for or entry plan.
* Equipment should go to the products page but with the equipment filter set.
* The other one is called all products and should to the standard products page (for now).
3. The find out more button does not go anywhere. I think maybe we need a page that summarises what we offer and the benefits of membership. On this page we should have an ability to buy one of the two plans, a link to the products page. etc - now points to about page
4. It would be nice to add our logo under the Fit For Life title on the header.
Ratings are showing on products add to cart page but we don not support ratings
5. It also says 15% on any of our products for life, but our discount is actually 10% - done
6. There is a checkbox on the checkout page under country, but no text to say what it is. - done
7. Sign out page layout looks odd, not quite central
8. We do not get a confirmation email after we sell something
9.  Tried to add a logo but its not displaying correctly: <!-- <img class="logo-icon left" src="{{ MEDIA_URL }}heart250.jpg" alt="Logo">
11. Orders page missing items column or else they cannot be seen, use djangouser to see an order
13. Code for username and membership status -  member ship status not indicating Life Member ship
14. Discount for members - need to confirm on all pages
16. Make footer _**WIP**_ - done
17. Make Navbar black with white text 
18: Remove link not working on cart Page. 
19. The link, now checkout our latest deals needs to be changed to continue shipping and take the user back to the plans page. _**WIP**_
20. Order History needs to be centered on the profile page. - done
21. Add to Cart Buttons on the products page are confusing because you have to click on the text to get them to work
22. Added test in the checkout page that might need formatting or centering. "Members can avail of a generous 20% discount on all orders,see our plans page"






## Product and Plan Details
2. The details for the plans need much more text, look at the detail page for the plan for example. https://8000-b21257e0-2b38-4ecc-9acc-ec7e9a9f2025.ws-eu01.gitpod.io/products/9/ 





## Django
1. Add Stripe Capability Added but not functional
2. Allow Cart details for members to be stored - Needs to be evaluated
3. Pagination - **Done**
4. Only members can see plans and get discounts
5. Get email working - Partially Done, **works on contact but not on registration**
6. The profile page does not show the current details. - **Done**
7. Sort by doe snot work on product page

### Create Tests for all Apps
1. Create a full test suite for the Product App and then use this as a template for all of the other Apps - **In progress**
