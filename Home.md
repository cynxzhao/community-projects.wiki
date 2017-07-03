Welcome to the community-projects wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Day 1](#day-1)
    * [Day 2](#day-2)
    * [Day 3](#day-3)

---

### App Design

#### Objective
This app allows users to start neighborhood projects (such as night watch, wall painting, etc) and to receive funding and support from neighbors or other nearby residents. This app will allow users to scroll through new projects, fund projects of their choice, as well as start their own.

#### Audience
This app targets basically anyone who lives in a neighborhood and has an electronic method of payment. It mainly targets people who care about their neighborhood and community as a whole.

#### Experience
As a normal user, I want to be able to post projects as well as occasionally donate to projects I'm interested in. As a power user, I want to be able to post a different project every day, and also contribute weekly to at least 15 other causes in order to benefit my community.

[Back to top ^](#)

---

### Technical

#### Screens
* 6 screens: home screen (with different groups and search by location) + diff tabs ||| submit page ||| group specific pages (with search for project function) ||| specific project pages ||| profile posts ||| profile profile


#### External services
* Firebase, Google maps, Paypal (add onto later!)


#### Views, View Controllers, and other Classes
* Views
  * 2 views (for the posts / profile split)


* View Controllers
  * 2 view controllers + 4 for the other pages

* Other Classes
  * cells (for the groups) ||| cells (posts) ||| search bar ||| Posts: Label, Text field (if author), Buttons (for donations/volunteers) ||| buttons (for the tabs at the bottom) ||| Profile: textfield (about me), textfield (contact info)


#### Data models
*

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Day 1
_finish the Profile function_
* MORNING: Set up basic layout of app, use SwipeViewController, & finish Personal Information page
* AFTERNOON: Set up My Posts page

#### Day 2
_finish the Home function_
* MORNING: Set up Home function default page: a page with the neighborhood groups the user is subscribed to
* AFTERNOON: Set up the page with the projects listed from new to old in that specific neighborhood group, as well as an in-depth description of a project after user clicks on one

#### Day 3
_finish the Submit function_
* MORNING: Set up a page that allows users to submit their own projects and have them appear in neighborhoods of their choice
* AFTERNOON: Polish up the app, fix any problems, etc

[Back to top ^](#)