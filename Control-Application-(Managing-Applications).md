## Managing Applications, Flights, and Sessions in LogUI Server<a href="https://www.tudelft.nl"><img align="right" width="100" src="./.img/logui.svg" /></a>

The Applications component allows you to view and add applications, flights, and sessions to the LogUI server. If you are unsure what these are, please [[read the Wiki page that explains the basic concepts behind LogUI|Basic-Concepts]], and then come back to this page to learn how to use the application.

### Applications

Applications currently stored in the database of your LogUI server instance can be listed by clicking on the *Applications* component icon, on the left of the screen. You will then see a screen similar to the one shown below.

![Listing Applications](./.img/control-applications-list.png)

If no applications are present on the system, you will be presented with a message instead of a table. Each row on the table provides the **application's name**, its **unique identifier** (a [UUID](https://en.wikipedia.org/wiki/Universally_unique_identifier)), a **timestamp of when it was created**, and the **number of flights** it has associated with it. [Click the row](#flights) to view the flights associated with the application (if any).

#### Adding a new Application

Creating a new application on the LogUI server instance is easy. Click the [`Add New Application`](#adding-an-application) button at the top right of the page, or the [`Add New Application`](#adding-an-application) button from the component menu links on the left. You will then be presented with a simple form, as shown below.

![Adding an Application](./.img/control-applications-add.png)

As can be seen in the screenshot above, only a single field needs to be supplied &mdash; the **name** of the application. Enter it and click the [`Add New Application`](#adding-an-application) button to submit the form, or push <kbd>ENTER</kbd>. You will then be redirected back to the application listing page, where the new application should now be present.

**Application names are unique. You cannot add two applications with the same name. This is is not a requirement of the server's data model, and can be removed at a later date if required.**

### Flights

Just like [viewing applications](#applications), flights can also be listed. To view flights for a specific application, simply click the row for the application in the application list view. You will then be presented with a page similar to the example screenshow presented below.

![Listing Flights](./.img/control-applications-flight-list.png)

Just as with the application listing, you can add a new flight by clicking the [`Add New Flight`](#adding-a-new-flight) button at the top right of the page.

For each row of the flight listing, you will see the following (from left to right).

* [A **flight status** indicator (in green or red).](#starting-and-stopping-flight)
* The **flight name**.
* The **domain** at which the flight resides (with a link to it).
* The **timestamp at which the flight was created** in the LogUI database.
* A count of the **number of sessions** that have been recorded for the given flight.
* A link to [view the **authorisation token**](#the-authorisation-token) for the flight in question.
* A link to [**download any logged interaction data**](#downloading-interaction-log-data) for the flight.

#### Adding a new Flight

    make sure you specify the domain correctly!
    use http://localhost if you run the thing locally, or in a file://

#### Starting and Stopping Flights

#### The Authorisation Token

### Sessions
- explain what the different icons mean

### Downloading Interaction Log Data