## Home Page
----------------
<br>

![Home Page](https://i.imgur.com/iaifUBa.png)

Our `Home Page` can be reached via this [URL](http://127.0.0.1:8000/).
We can find on our landing page the slogan of our brand as well as buttons that allow you to navigate on the different pages of our web application.

* The `Product` button redirects the user to the `Product Page`.
* The `Widgets` button redirects the user to the `Widgets Page`.
* The `Contact` button redirects the user to the `Contact Page`.
* The `Sign In` button redirects the user to the `Login Page`.
* The `Free Trial` button redirects the user to the `Register Page`.
* The `Get Started Free` button redirects the user to the `Login Page`.

<br>

## Register Page
----------------
<br>

![Register Page](https://i.imgur.com/a6ouu5S.png)

Our `Register Page` can be reached via this [URL](http://127.0.0.1:8000/accounts/register).
A `Sign In` button is available to redirect to the `Login Page`.
This page is a form that the user can use to create their account.
He must fill in his `username`, his` email` and his `password`.
Checks have been put in place such as checking that the `username` and the` email` address does not already exist. In addition, the password has a security verifying that it respects certain rules :

- Your password can't to be too similar to your other personal information.
- Your password must contain at least 9 characters.
- Your password can't be a commonly used password.
- Your password can't be entirely numeric.
- Your password must contain at least 1 digit, 0-9.
- Your password must contain at least 1 uppercase letter, A-Z.
- Your password must contain at least 1 special character: ()[]{}|\`~!@#$%^&*_-+=;:'\",<>./?

<br>

## Login Page
----------------
<br>

![Login Page](https://i.imgur.com/DlxDTcH.png)

Our `Login Page` can be reached via this [URL](http://127.0.0.1:8000/accounts/login).<br>
A `Sign Up` button is available to redirect to the `Register Page`.<br>
This page is a form that the user can use to connect to your account.
He must fill in his `username` and his` password`.

<br>

## Support Page
----------------
<br>

![Support Page](https://i.imgur.com/yzRmFfL.png)

Our `Support Page` can be reached via this [URL](http://127.0.0.1:8000/support).
It is only accessible if the user is connected. If he doesn't, he is redirected to the `Login Page`.
On this page, the user can contact support for help on one of the following categories :

- I have a problem with a bug.
- I have a problem logging in.
- I have a problem with one or more widgets.
- Other.

He can then write a message to detail his problem so that support has as much information as possible.

![Support Page](https://i.imgur.com/qxUC73W.png)

Once the request has been sent to support, a message tells you that your request has been sent and that you will receive a summary by email in the next few minutes.

![Mail Confirmation](https://i.imgur.com/OCRZ02v.png)

<br>

## Shop Page
----------------
<br>

![Shop Page](https://i.imgur.com/qllqdaQ.png)

Our `Shop Page` can be reached via this [URL](http://127.0.0.1:8000/dashboard/shop).
It is only accessible if the user is connected. If he doesn't, he is redirected to the `Login Page`.
On this page, the user can see the different widgets that are available in the store. He can choose those who are interested and install them using the `install` button on his dashboard.
Likewise, he can uninstall a widget by clicking on the `uninstall` button.
Each widget is represented with a `name`, the `category` to which it belongs and an `image` to illustrate it.

<br>

## Dashboard Page
----------------
<br>

![Dashboard Page](https://i.imgur.com/nD6tcmb.png)

Our `Dashboard Page` can be reached via this [URL](http://127.0.0.1:8000/dashboard).
It is only accessible if the user is connected. If he doesn't, he is redirected to the `Login Page`.
On this page, the user can see the different widgets he has installed from the `Shop Page`. In addition, he can interact with them very simply.
The maximum number of widgets that can be installed is `unlimited` and each widget will be placed next to each other on the dashboard.

<br>

## Settings Page
----------------
<br>

![Settings Page](https://i.imgur.com/SRhEXzZ.png)

Our `Settings Page` can be reached via this [URL](http://127.0.0.1:8000/dashboard/settings/).
It is only accessible if the user is connected. If he doesn't, he is redirected to the `Login Page`.

On this page, the user can modify his parameters. He can :

* Activate `email` notifications
* Activate `SMS` notifications
* Activate `sounds`
* Activate `dark mode`
* Activate `christmas mode`

Once the changes have been made, he must click on the `Save Settings` button to save his choices.

<br>

## Profile Page
----------------
<br>

![Profile Page](https://i.imgur.com/JE6ukaA.png)

Our `Profile Page` can be reached via this [URL](http://127.0.0.1:8000/dashboard/profile/).
It is only accessible if the user is connected. If he doesn't, he is redirected to the `Login Page`.

On this page, this user can see his profile with his personal information like:

* His `profile picture`
* His `pseudo`
* His `lastname`
* His `firstname`
* His `email`
* His `phone number`
* His `address`
* His `city`
* His `country`

In addition, he can modify all this information and apply the changes by clicking on the `Save` button.

<br>