# ![MEN Stack CRUD App Project - Project Details](./assets/hero.png)

## Notes and guidance

### Project recommendations

Many apps you interact with daily can provide inspiration for this project as they are full-stack CRUD apps!

Lean towards building an app that manages or tracks things of personal interest to you.

Avoid things like games, portfolio sites, marketing, or e-commerce sites.

### Getting started

Here are some quick tips to get your project started:

- Discuss your app idea with an instructor to get feedback before you dive too deep into planning.
- ***Keep it simple.*** Minimum Viable Product (MVP) functionality that looks great and works well is better than extra functionality added to an app without polish.
- Theme your app to give it a personal touch.
- Prioritize and implement user stories step-by-step, one at a time. Develop features in a way that allows you to test as you go - try your best to follow the flow of data through your app.
- Regularly review the project requirements to ensure you're on track to pass the project. A printable version of the project requirements can be found [here](../project-requirements/assets/project-requirements.pdf).
- Add comments to your code where it makes sense to do so. Most code is self-documenting, and you shouldn't add comments explaining the obvious. Ideally, comments should explain the ***why*** of code where it's necessary.

### Project assistance

Your instructor team will provide guidelines for reaching out for help during project week.

## Presentation ideas

You will have a maximum of 5 minutes to present your project:

- Discuss the app. Including details about why you chose the app is a nice touch.
- Use the app! Demo full-CRUD data operations.
- Briefly show off something unique in your code or a piece of code you're particularly proud of.
- Share your experience with the project - what was challenging, what did you gain from building this project?


# Open House Project Presentation Example

## 1. Introduction — 30 seconds

Hello, my project is called **Open House**.

Open House is an application where users can create and browse property listings. Users can also save properties as favorites and ask questions about a listing.

I chose this idea because searching for property is common in Bahrain, and I wanted to build an app that organizes important listing information in one place.


## 2. Demonstrate the App — 2 minutes

First, I will sign in to my account.

After signing in, I can see the navigation links for creating and viewing listings.

### Create

I will start by creating a new listing.

I will enter:

* A street address
* A city
* A price
* The property size

When I submit the form, the new listing is saved to MongoDB.

This is the **create** part of CRUD.

### Read

Now I can see the listing on the listings index page.

The index page displays all available listings.

I can select the listing to open its show page. The show page displays the full property information and the name of the user who created it.

These pages demonstrate the **read** part of CRUD.

### Update

Because I created this listing, I can see an edit button.

I will edit the price and submit the form.

The application sends a `PUT` request, updates the listing in MongoDB, and redirects me back to the show page.

This is the **update** part of CRUD.

### Delete

Finally, I can delete the listing.

The application sends a `DELETE` request and removes the listing from the database.

This completes full CRUD:


## 3. Discuss the App — 45 seconds

The application uses the MEN stack:

* MongoDB stores the data
* Express handles requests and routes
* Node.js runs the server
* EJS creates the views

The application also includes session authentication.

A user must create an account and sign in before using protected features. Each listing stores an `owner`, which connects the listing to the user who created it.

Users can browse all listings, but only the owner can edit or delete their own listing.


## 4. Code I Am Proud Of — 1 minute

One part of my code that I am proud of is the authorization check in my delete controller.

```javascript
const deleteListing = async (req, res) => {
  const foundListing = await Listing.findById(req.params.listingId)

  if (foundListing.owner.equals(req.session.user._id)) {
    await Listing.findByIdAndDelete(req.params.listingId)
    res.redirect("/listings")
  } else {
    res.render("error.ejs", {
      msg: "You do not have permission to do that."
    })
  }
}
```

Before deleting the listing, the controller compares the listing owner with the signed-in user.

This is important because hiding the delete button is not enough. A user could manually send a request to the server.

This check protects the data on the server and prevents users from deleting another person’s listing.

I also added embedded questions to each listing. This allows users to ask questions without creating a separate question collection.


## 5. Project Experience — 45 seconds

One challenge was understanding how all the parts of the MEN stack connect.

For one feature, I usually needed:

* A model
* A route
* A controller function
* An EJS view
* A form or link

Authentication and authorization were also challenging because I needed to think about which users could access each action.

By building this project, I gained more confidence with Express routes, Mongoose queries, EJS views, session authentication, and debugging.

The project helped me understand how data moves from a form, through the server, into MongoDB, and back to the browser.

Thank you.
