### Testing Procedure 
To test all the features follow these instructions, also there should be small integration tests for them to easily test. The philosophy here is that user testing is the most crucial part, so the steps are listed below. We skip integration testing as user testing is done and it has downsides such as reporting errors when not there, using a lot of time, time consuming to change as apps change often. Widget testing can test that widgets behaved as expected and unit testing can test that the business logic is correct; they are used to supplement the user testing. DEVICE: IDEALLY HAVE ONE IPHONE (PROFILE MODE) AND ONE ANDROID

Testing scroll sometimes need another syntax: https://stackoverflow.com/questions/56291806/flutter-how-to-test-the-scroll

### Manual tests
Authentication
* Try empty fields
* Create a new user with wifi
* Try to login to test email verification and with wrong credentials
* Verify email, login again, then logout
* Reset email and login and logout again, reset wrong email
* Remove wifi, then try to create a new account, login and reset password
* Login with wifi, then remove wifi and try to log out

Books
* Lead books list, scroll down to load more books (check length should be double)
* search for a specific book, then search for another book
* clear search should go back to all books
* Select a book to go to deals page
* disconnect from wifi and reload the app
* try to search for a book and clear search

Deals 
* select the image to enlarge it and close it
* add a deal with and without description, different prices and different locations, different quality
* check that it is in profile page
* follow a book, check its in the follow page
* check notifications work with and without wifi
* Add deal 20 deals and go out and back in scroll down check length should be 20
* filter the deals based on just price, just location, just quality. price and quality, then all, check paging again, clear filter and check paging again!
* lose wifi reload app enter a deal, chieck image, add deal and filter and paging
* log out create a new user and log back in
* load the same deal page and deals

Presence
* Log in from the other user and check presence
* Go in and out from the app
* Lose and regain wifi
Close and reopen app
* log out
* Multiple devices: log into account 1 on both devices check deals page, log out from one and into account 2 should be online still. log out from account 1 on the first device account 1 should now be offline in account 2’s screen.

Messages
* Send a text message from one user, should not be seen
* Enter chat from the other user check seen status
* Send message from the other user
* send camera image from a user (Iphone image rotated)
* send a photo library image from a user
* send current location from a user
* send a selected location from a user
* open both locations in google maps
* send messages until the paging kicks inn ca 12 messages
* log in from the other user, then log out and in from 1 user check seen should be 10
* then log out and login to other user load all messages, logout back to first all should be seen
* lose wifi and send all 3 types of messages
* send fast message with and without wifi
* check notification does not appear in chat page, but should appear elsewhere
* check notification without wifi (iOS needs key in firebase dev has not it)

Profile
* Check you own profile
* Change image
* Change name
* Remove deals, check that they are removed from deals page as well
* disconnect from wifi
* try changing profile image, name and removing deals
* change deal with and without wifi
* connect to wifi, see others profile, send a message
* disconnect from wifi, se profile again send message again

Follow
* remove a follow with and without wifi

Spesial Authentication: Delete the user
* log into an account on two devices, and delete user from one of them
* check that the other doesn't mess anything up
* log in to another account who has been in touch with the deleted and check data functions as it should

### BDD tests 
(focus on the behavior what the system should do rather than the implementation how it should do it) in any test even at the unit test level) Test name should start with the word “Should” after that break that down to given, when then steps.
* When user updated image, the image should be updated on every place its shown
* When user adds a deal it should be added for books and user profile and deals count should increment by 1
* When user opens a bottomsheet it should be visible even with a keyboard on the screen
* When user deletes a deal it should be deleted from profile and books as well as decrement deals count by 1
* When user loads messages, books, follow or deals it should load pageSize only 
* When the user scrolls at the end of the screen it should load an additional page size books, messages, follow or deals.
