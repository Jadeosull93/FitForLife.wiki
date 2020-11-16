# To Do List
[Return to Project Outline](https://github.com/Jadeosull93/FitForLife/wiki/Project-Outline)
## Research
1. Find previously submitted projects and check level of functionality - [Completed](https://github.com/Jadeosull93/FitForLife/wiki/Done-List#research)


## HTML Design

1. We need a design for the user profile page. This can be based on the one in boutique but must also include details of their plan subscription, when it expires, when purchased. Links to the score cards over the previous months (maybe this needs a separate page). Their league position. A history of recent purchases. Look at other profile pages and see what else might be useful. - _**WIP**_
2. Complete text at the end of the home page near the animated icons. There are three so they should do the following:
* Plans should go to the plans page or go to the detail page for or entry plan.
* Equipment should go to the products page but with the equipment filter set.
* The other one is called all products and should to the standard products page (for now).
3. The find out more button does not go anywhere. I think maybe we need a page that summarises what we offer and the benefits of membership. On this page we should have an ability to buy one of the two plans, a link to the products page. etc
4. It would be nice to add our logo under the Fit For Life title on the header.
5. The profile page needs:
* An indication of our membership, what we ordered, anything else?
6. Maybe we still need some sort of community board, but not sure.
7. Sign out page layout looks odd
8. Register page also looks wrong too narrow
9. Product filter is now broken **- Fixed**
10. Pagination needs work
11. Orders page missing items column or else they cannot be seen, use djangouser to see an order
12. Remove SKU - **Complete**
13. Code for username and membership status -  **Complete**
14. Discount for members
15. Add who we are on landing page 
16. Make footer _**WIP**_
17. Make Navbar black with white text 
18: Remove link not working on cart Page. 
19. The link, now checkout our latest deals needs to be changed to continue shipping and take the user back to the plans page. _**WIP**_
20. Order History needs to be centered on the profile page.
21. Add to Cart Buttons on the products page are confusing because you have to click on the text to get them to work
22. Added test in the checkout page that might need formatting or centering. "Members can avail of a generous 20% discount on all orders,see our plans page"






## Product and Plan Details
1. Add a second plan to the database. **- done**
2. The details for the plans need much more text, look at the detail page for the plan for example. https://8000-b21257e0-2b38-4ecc-9acc-ec7e9a9f2025.ws-eu01.gitpod.io/products/9/ 
3. The plans page needs a pit more work, it appears off center with the image on the left and the text on the right. **- done**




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
