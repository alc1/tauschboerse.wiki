# Requirements
## User Stories
### [Simple Trade](https://github.com/alc-hsr/tauschboerse/wiki/Simple-Trade)
### Long winded trade
### Trade where one article becomes unavailable
## Use Cases
![UseCases_UserProfile](https://github.com/alc-hsr/tauschboerse/blob/master/docs/diagrams/UseCases_UserProfile.png)
### User registration
Any user is able to create an account. Therefore a name, an email address and a password are required.
### Login
After creating an account a user is able to login with his email address and password. After login the user is able to use all features of the application
### Logout
As soon as the work is done the user can logout for security reasons.
### Edit user profile
A logged in user has access to his user profile where he can edit the profile settings such as name, email address and password.
### Delete user profile
If a user doesn't need his account anymore, he can delete his profile. In reality the account will just be deactivated.
### Add article
In order to be able to trade within this application a user must add articles to his profile. He can create articles with the following data: Title, description, pictures, categories.
### Edit article
Since an article has been added, it can be modified.
### Delete article
If an article is not yet used in an exchange transaction it can be completely deleted, otherwise it just can be made invisible/deactivated.
### Display transactions
In an overview a user can see his exchange transactions, optionally filtered by its state (e.g. requested, declined, ...).
### Display transaction
When a transaction has been selected its details such as requested and offered articles become visible and further actions on the transaction are available there.
### Simple search for articles
### Extended search for articles
### Display article
### Add Article to transaction
### Submit offer
### Accept offer
### Reject offer
### Make counter-offer
### Cancel transaction
## Abgrenzungen

# Detail Specification
## Data Model (Database)
![DatabaseModel](https://github.com/alc-hsr/tauschboerse/blob/master/docs/diagrams/DatabaseModel.png)
## Class diagrams
## Activity diagrams
## RESTful API

* GET `/api/users/`<br>
Retrieves all users in the following JSON format:
<pre>
{"users":[
    {"email":"text","name":"text","registration":"date","_id":"text"},
    ... more users ...
]}
</pre>

* POST `/api/users/`<br>
Creates a user with the data from the client:
<pre>
{"credentials":{"email":"text","name":"text","password":"text","passwordConfirmation":"text"}}
</pre>
Returns the token as after login when user has been created successfully:
<pre>
{"token":"text"}
</pre>

* GET `/api/users/:userId`<br>
Retrieves the user with the given `userId` in the following JSON format:
<pre>
{"user":{"email":"text","name":"text","registration":"date","_id":"text"}}
</pre>

* GET `/api/users/:userId/articles`<br>
Retrieves the articles of the user with the given `userId` in the following JSON format:
<pre>
{"articles":[
    {"title":"text","description":"text","_id":"text","user":{"name":"text","_id":"text"}},
    ... more articles ...
]}
</pre>

* POST `/api/users/auth`<br>
Login with the data from the client:
<pre>
{"credentials":{"email":"text","password":"text"}}
</pre>
Returns the token when the user logged in successfully:
<pre>
{"token":"text"}
</pre>

* GET `/api/articles/:articleId`<br>
Retrieves the article with the given `articleId` in the following JSON format:
<pre>
{"article":{"title":"text","description":"text","_id":"text","user":{"_id":"text","name":"text"}}}
</pre>

## Components
## UI
### Pages/Routes on client

* `/`<br>
Home/Start page or redirect to `/marketplace`.
Accessible for all users.

* `/marketplace`<br>
Page for the marketplace.
Accessible for all users.

* `/article/:articleId`<br>
Detail page of the article with this `articleId`.
Accessible for all users.

* `/user/:userId/transactions`<br>
Overview about all exchange transactions of the user with this `userId`.
Only accessible for the user with this `userId`.

* `/user/:userId/articles`<br>
Overview about all articles of the user with this `userId`.
Only accessible for the user with this `userId` (could be opened for logged in users, but with read access only).

* `/user/:userId/details`<br>
Overview about the profile informations of the user with this `userId`.
Only accessible for the user with this `userId`.

* `/registration`<br>
Registration page.
Only accessible for users which are not logged in.

* `/login`<br>
Login page.
Only accessible for users which are not logged in.

### Navigation
