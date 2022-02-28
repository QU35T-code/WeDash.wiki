The Dashboard project is a project that consists of developing a dashboard.
To do this, we have implemented a web application that works like [Netvibes](https://www.netvibes.com/en).

## Features

The app offers the following features:
  - The user registers on the application in order to obtain an account (see User management)
  - The registered user then confirms his registration on the application before being able to use it (see
Authentication / Identification)
  - The application then asks the authenticated user to subscribe to the Services (see Services)
  - Each Service offers Widgets (see Widgets)
  - The authenticated user composes his dashboard by inserting previously configured widget instances
(see Dashboard & Widget Instance)
  - A Timer refreshes the information displayed by the different widget instances present on the
Dashboard (see Timer)

## User management

The application focuses on the information that users view, it offers a kind of management of this information.
To do this, a user management module has been created.
The web application offers unauthenticated users to register via a form.
An administration section is present to manage the users of the site.

## Authentication / Identification

The use of the application requires knowing the user in question.
To do this, several features have been developed:
  - A method of user authentication via a username / password.
  - A method of identifying users via OAuth2 (for example [Yammer](https://www.yammer.com/) / [Twitter](https://twitter.com/) / [Facebook](https://www.facebook.com/)).

## Services

The purpose of the application is to display information from different Services ([Office365](https://www.office.com/), [Yammer](https://www.yammer.com/), [OneDrive](https://onedrive.live.com/about/fr-fr/signin/)).
You must first ask the authenticated user to select the Services for which he has an account.
It will be necessary to ask users to subscribe to these Services.
The Available Services offered to the user correspond to the list of Services managed by this web application, i.e. the list of Services offering Widgets.
Certain Services which do not require identification, for example a Weather Service, will be available by default for any authenticated user, the others will have to be hidden until the user logs in through the application.

## Widgets

Each Service will offer Widgets. Widget instances can be added to the dashboard after being configured.
Widgets:
- Service weather forecast
- Temperature display for a city V
- Exchange of services
- Display the exchange rate of an M1 / ​​M2 currency pair
- Display of the evolution of the price of an A share
- Service cinema
- Display of the list of screenings of the day for cinema C
- RSS service
- Display the list of the last N elements of the flow F
- Steam service
- Display of the number of players for the game J
- Google Map service
- Display of the route between the current position and an address A using the means of transport MT
- Youtube service
- Display of the number of subscribers for channel C
- Show number of views for video V
- Display of the last N comments for the video V
- Reddit service
- Display of the last N messages for subreddit S

## Dashboard & Widget instance

The main page of the application represents the Dashboard. From the latter, the authenticated user can:
- Add a new Widget instance by asking the user to:
- Select a widget
- Configure the previously selected Widget
- Enter the preconfigured refresh rate of the Widget
- Add the widget on the dashboard
- Reconfigure a Widget instance present on the Dashboard
- Move a Widget instance present on the Dashboard
- Delete a Widget instance present on the Dashboard

## Timer

The purpose of this essential element of the application is to refresh the information presented by instances of the Widget
present on the dashboard.
To do this, for each Widget instance present on the Dashboard will communicate to the Timer its refresh rate
so that it triggers the necessary updates at the right time.