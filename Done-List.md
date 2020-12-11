# Done List
[Return to Project Outline](https://github.com/Jadeosull93/FitForLife/wiki/Project-Outline)
## Tasks Completed
1. The profile page has both a username and name box but we only show username - think this is ok user would sign up with name and handy for shipping
16. Make footer _**WIP**_ - done
22. Added test in the checkout page that might need formatting or centering. "Members can avail of a generous 20% discount on all orders,see our plans page"
19. The link, now checkout our latest deals needs to be changed to continue shipping and take the user back to the plans page. _**WIP**_
20. Order History needs to be centered on the profile page. - done
13. Code for username and membership status -  member ship status not indicating Life Member ship
11. Orders page missing items column or else they cannot be seen, use djangouser to see an order
7. Sign out page layout looks odd, not quite central
2. Complete text at the end of the home page near the animated icons. There are three so they should do the following:
* Plans should go to the plans page or go to the detail page for or entry plan.
* Equipment should go to the products page but with the equipment filter set.
* The other one is called all products and should to the standard products page (for now).
6. There is a checkbox on the checkout page under country, but no text to say what it is. - done
3. The find out more button does not go anywhere. I think maybe we need a page that summarises what we offer and the benefits of membership. On this page we should have an ability to buy one of the two plans, a link to the products page. etc - now points to about page
* We need a design for the user profile page. This can be based on the one in boutique but must also include details of their plan subscription, when it expires, when purchased. Links to the score cards over the previous months (maybe this needs a separate page). Their league position. A history of recent purchases. Look at other profile pages and see what else might be useful. - _Complete_
* Complete the description for the three plans. A plan name, a summary description (5-6 lines), a detailed description using comma separated bullet points. It does not include the workouts, that only appears on the score card. -[Completed]
* Complete the text for each of the workouts in the database. Use the admin page to do this.  Each workout has a name, description, instructions and a small icon image. - _**[Completed] Note: Do we need to make the images smaller, they seem very big?**_
* We currently have 8 products, 4 bars and 4 drinks. Complete the descriptions for these and find the followings:<br/>
> a. Four more names for bars.<br/>
> b. For powder based products that we could sell, add these as products using admin. Don't worry about the images for now, just complete names, part numbers and descriptions. Follow the FFL naming convention.<br/>
> c. Find 8 fitness, muscle building accessories we could sell. Add these as products using admin interface. We do not sell large items so these should be items like wrist bands, small weights, stretch ropes or bands, a floor mat. We need to find images for these that do not have brand information on them or images whose brand information is easily covered. Send the pictures to me, ideally 1920 X 1080 resolution, but not essential.<br/>
* Remove the sort option on the plans page. - done
* How do we fix different lengths in cards, do we need to resize the images? - done
* Fix display of plans, two to a row. - done
* Complete a design for the plan subscription that we can put in the product store. This should be like a membership card with the FFL branding (I have png files for our logo, use the bebas font if possible. We need one for each plan, use the image associated with the plan. - [Completed]
9. Product filter is now broken **- Fixed**
10. 8. Register page also looks wrong too narrow - Fixed
10. Pagination needs work - Fixed
11. Remove SKU - **Complete**
**After Review with Tutor**
5. Change text of discount percentage - done
6. Remove empty space at top of pages on mobile devices - done
7. Change button format so you don't have to click in middle - done 
8. Centralise update info button, add padding to delivery info section - done 
9. Pagination buttons - mobile - resize - done
10 Change dollar to euro on checkout page - done
12. It also says 15% on any of our products for life, but our discount is actually 20% - done
14. On the product detail page qty text is not displaying correctly - done
15. We need to link in all the admin pages - Done
12. Link text is showing as white and is invisible - done 
11. Ratings are showing on products add to cart page but we don not support ratings - can't see this?
7. Make sure add products validation works
6. Remove rating from add product page
1. Need to add client side Javascript form validation to all forms: - numbers / letters only for certain fields - Added t contact form
2. Messages less than 10 characters should not be sent- I added code for this but it would be good for the boxes or text to turn green when valid. Also, it there a way of hiding the message box error message, its a span.
5. I think the plans page needs text explaining that purchasing a membership gives access to all plans. We need to think about this because it is confusing, it looks like you are purchasing individual plans. - done

## Product and Plan Details
1. Add a second plan to the database. **- done**
3. The plans page needs a pit more work, it appears off center with the image on the left and the text on the right. **- done**
2. The details for the plans need much more text, look at the detail page for the plan for example. https://8000-b21257e0-2b38-4ecc-9acc-ec7e9a9f2025.ws-eu01.gitpod.io/products/9/ 


##Django
3. Pagination - **Done**
4. Only members can see plans and get discounts
6. The profile page does not show the current details. - **Done**
7. Add Stripe Capability Added but not functional - **Done**
8. Get email working - Partially Done, **works on contact and registration, but not confirmation of order**


## Research Completed
1. Previously submitted projects and check level of functionality
* https://poster-king.herokuapp.com/products/
* Repo: https://github.com/cfaulkner985/poster-king

* https://thatawkwardartist.herokuapp.com/
* repo: https://github.com/Gareth1980/thatawkwardartist

* https://codewouter-the-woodworks.herokuapp.com/
* repo: https://github.com/codewouter/milestone4-the-woodworks

* https://kyles-crittersv1.herokuapp.com/
* Repo: https://github.com/Trevbytes/kyles_critters

[Turn Games](https://turn-games.herokuapp.com/games/?special_offers=free&sort=name&direction=asc)
