# To Do List
[Return to Project Outline](https://github.com/Jadeosull93/FitForLife/wiki/Project-Outline)
## Research
1. Find previously submitted projects and check level of functionality - [Completed](https://github.com/Jadeosull93/FitForLife/wiki/Done-List#research)


## HTML Design
1. Design the HTML for the Score Card. Use the mockup and initial design should just use a place holder for the workout details that will come from the database. Each workout should be a card with an small image/icon for that exercise, a description, brief instructions, a column indicating the points associated with that exercise and a empty box to enter the number of repetitions completed. The box should default to zero. - No longer needed
The base of the page should show a total and a summary of league position.
2. We need a design for the user profile page. This can be based on the one in boutique but must also include details of their plan subscription, when it expires, when purchased. Links to the score cards over the previous months (maybe this needs a separate page). Their league position. A history of recent purchases. Look at other profile pages and see what else might be useful. - WIP
3. Design the HTML for the weekly and Year to date League tables. One page will probably do both, but may be styled slightly differently. - No Longer needed


## Product and Plan Details
1. Complete the description for the three plans. A plan name, a summary description (5-6 lines), a detailed description using comma separated bullet points. It does not include the workouts, that only appears on the score card. -[Completed]
2. Complete the text for each of the workouts in the database. Use the admin page to do this.  Each workout has a name, description, instructions and a small icon image. - [Completed]
3. We currently have 8 products, 4 bars and 4 drinks. Complete the descriptions for these and find the followings:<br/>
a. Four more names for bars.<br/>
b. For powder based products that we could sell, add these as products using admin. Don't worry about the images for now, just complete names, part numbers and descriptions. Follow the FFL naming convention.<br/>
c. Find 8 fitness, muscle building accessories we could sell. Add these as products using admin interface. We do not sell large items so these should be items like wrist bands, small weights, stretch ropes or bands, a floor mat. We need to find images for these that do not have brand information on them or images whose brand information is easily covered. Send the pictures to me, ideally 1920 X 1080 resolution, but not essential.<br/>
4. Complete a design for the plan subscription that we can put in the product store. This should be like a membership card with the FFL branding (I have png files for our logo, use the bebas font if possible. We need one for each plan, use the image associated with the plan. - [Completed]

## Django
### Add Stripe Capability
Added but not functional

### Allow Cart details for members to be stored
Needs to be evaluated

### Create Tests for all Apps
1. Create a full test suite for the Product App and then use this as a template for all of the other Apps - In progress
