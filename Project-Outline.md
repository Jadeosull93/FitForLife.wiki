# Fit For Life Project Outline
[Main Wiki Page](https://github.com/Jadeosull93/FitForLife/wiki)

[[To Do List]]<br/>
[[ Done List]]<br/>
[[ Project Notes]]<br/>

Fir For Life is a company that offer products for those interested in fitness, muscle build and healthy lifestyles. They have a number of premium branded products which can only be purchased through their website.

In addition to the products they also offer a number of plans  available only to members. There are three plans available Cardiovascular, Muscle building and Weight Loss. A member can sign up for an annual subscription to one of these three plans and that subscription also provides access to a discount on FFL's branded products of 20%. The cost of a yearly subscription is 100 Euros. 

A user who has purchased a subscription can access their plan which consist of a series of workouts. These workouts are described in detail and each workout has an associated score (or Points value). These workouts must be completed everyday by the user to stay on plan. The user can access a score card which has a list of workouts; they complete this score card by entering the workouts completed and the number of repetitions for a given day.

There is a community league and each user on a plan can compete against other users in the community league table.

Non-members can purchase products and plans, but unless they purchase a plan they cannot access the plan score cards, access the community league or avail of the members discount.
# Mockups
## Plans Page
The Plans Pages shows a list of the three available plans.<br/>
![Plan Page](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFLMochupPlansPage.jpg)

## All Products Page
The All Products Page allows a user to browse through all available producers and select one or more to purchase. The price shown will be the full price excluding membership discount. Both members and non-members can purchase products. Selecting the 'Add to Cart' button will bring us to the Individual Products Page.<br/>
![All Products Page](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFLMocupAllProductsPage.jpg)

## Individual Products Page
This page has a more detailed description of the product. The user can select the quantity and if a member can see the discount of 20%.<br/> 

![Individual Product Page](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFLMockupProductPage.jpg)

# Score Card
This popup or modal shows the users score card for a particular week. They can enter the number of repetitions completed and the card will calculate a total score.<br/> 
Each row is a css card associated with a workout has the following detail: <br/>

![Score Card](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFLMockupScoreCard.jpg)

An image associated with the workout <br/>
![Ham Stretch](https://github.com/Jadeosull93/FitForLife/blob/master/media/HamstringStretch.jpg)<br/>
* Work out name
* Workout description
* Workout instructions
* The associated points for one iteration.
* An empty box that accepts a value between 0 and 1000. It defaults to 0 and only accepts numbers.
* The card should change colour, enlarge or hover when the user enters it.
## Creating a score card
* The user can create a score card from his profile page.
* When a score card is created it is initially blank.
* A score card is associated with a particular week,user and plan. 
* Once created the user can complete the card and save the results.



# Weekly League Table
* The weekly league table page lists the top points scores for a particular plan.
![Weekly League Table](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFLMockupLeagueTablePage.jpg)

# Year To Date League Table
* The year to date league table page lists the top points scores for a particular plan for the year to date.
![Year To Date League Table](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFlMockupYearToDataLeague.jpg)


# Cart Page
* A page showing the shopping Card Contents

# Profile Page
* A page showing the User Profile
![Profile Page](https://github.com/johnosbb/FullStackDeveloper/blob/master/FFLMockupProfilePage.jpg)
