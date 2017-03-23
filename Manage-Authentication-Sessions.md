The goauth package you connectors to databases to store user sessions and invalidate them after a fixed amount of time. The implementation provides a default database scheme that you can alter and methods to directly communicate with [gorilla sessions](http://www.gorillatoolkit.org/pkg/sessions).
Currently MySQL, postgres and sqlite3 are supported. But the use of sqlite3 may seem tempting, but it is really slow with storing unique key strings.

## Short Example
Here is a very small example that shows you the basic usage. However, you should continue reading the docs because this is very important stuff.

First you need an instance of a [SessionController](https://godoc.org/github.com/FabianWe/goauth#SessionController). This type is used to controle the sessions via functions. It requires a *handler* of type [SessionHandler](https://godoc.org/github.com/FabianWe/goauth#SessionHandler) that is used to handle the actual storage (could be anything, something in place or a database storage). There are some function that put the correct handler directly inside a new controller, like [NewPostgreSessionController](https://godoc.org/github.com/FabianWe/goauth#NewPostgreSessionController).
```go
db, openErr := sql.Open("postgres", "<YourConnectionInformation>")
if openErr != nil {
	log.Fatal(openErr)
}
c := goauth.NewPostgreSessionController(db, "", "")
if initErr := c.Init(); initErr != nil {
	log.Fatal(initErr)
}
```
Call the `Init` method every time you start your app, this should not end in any errors. The storage information (for example the database table) gets only created if it does not exist already.

Let's ignore the arguments for a minute, we'll come back to that later.

If a user logged himself in via a login form (or whatever you do) you can create a new session for the user with the function [CreateAuthSession](https://godoc.org/github.com/FabianWe/goauth#SessionController.CreateAuthSession):

```go
data, key, session, err := controller.CreateAuthSession(r, store, 1, time.Duration(10*time.Minute))
```
The required arguments for this method are:

 1. `r *http.Request`The request object of the user.
 2. `store sessions.Store` : The session store from the [gorilla sessions package](http://www.gorillatoolkit.org/pkg/sessions).
 3.  Some object that identifies the user you use to identify the user in the sessions database. There is a special type [UserKeyType](https://godoc.org/github.com/FabianWe/goauth#UserKeyType) that is simply an `interface{}`. Usually you would use some kind of integer id. In the example above we created a session for the user with the id 1.
 4. A [time.Duration](https://golang.org/pkg/time/#Duration) that specifies how long you consider the login session valid. Note that in cookies, that are used for golang secure sessions, the expiration time is meassured in an `int` (seconds). So you should set this to a reasonable value, let's say a month.

It returns the following values:

 1. `data *SessionKeyData`: This object contains the information that was saved to the storage. It contains: The user, the time the session was created and the time the session becomes invalid.
 2. `key string`: The string that was used to identify this auth session. This is a random string of a certain length, the default uses random strings of length 64.
 3. `session *sessions.Session`: The [gorilla session](http://www.gorillatoolkit.org/pkg/sessions#Session) that stores the key.
 4.  `err error`: If an error occurred.

More details follow below. But note that this function does not save the session, you have to call the [Save](http://www.gorillatoolkit.org/pkg/sessions#Session.Save) function yourself!

To validate a session use [ValidateSession](https://godoc.org/github.com/FabianWe/goauth#SessionController.ValidateSession):
```go
data, session, err := controller.ValidateSession(r, store)
```
This method requires the following arguments:

 1. `r *http.Request`The request object of the user.
 2. `store sessions.Store` : The session store from the [gorilla sessions package](http://www.gorillatoolkit.org/pkg/sessions).

It will lookup the session details and return the user information. `data` is again of type `*SessionKeyData` and contains the user that was used for lookup. The session is the session from the store.

More details below. It will update the `MaxAge` of the cookie, but again does not call `Save`.

To end a session, i.e. delete it entirely, you can use [EndSession](https://godoc.org/github.com/FabianWe/goauth#SessionController.EndSession).
```go
err := c.EndSession(r, store)
```
This will set the cookie `MaxAge` to 0 and also remove the key from the database.

## Deleting Invalid Keys
At some point a key becomes invalid, but it remains in the database. So you should periodically delete all invalid keys or your database will contain much useless data. You could write your own cron job and call `DeleteInvalidKeys` for that or simply use [DeleteEntriesDaemon](https://godoc.org/github.com/FabianWe/goauth#SessionController.DeleteEntriesDaemon):

```go
c.DeleteEntriesDaemon(time.Duration(24*time.Hour), nil, true)
```
This will start a goroutine that clears the storage every day.
The arguments are:

 1. `sleep time.Duration`: The time after which the storage gets cleared again.
 2. `ctx context.Context`: A [Context](https://golang.org/pkg/context/#Context). Set to nil if you don't want to use it. Otherwise the function will listen on the `ctx.Done` channel and end the method if a parent context gets cancelled. See example below.
 3. `reportErr bool`: If set to true any error reported while removing the keys gets logged to stderr.

Here is an example of how to cancel this method (i.e. stop it):
 
```go
b := context.Background()
ctx, cancelFunc := context.WithCancel(b)
c.DeleteEntriesDaemon(time.Duration(5*time.Second), ctx, true)
time.Sleep(15 * time.Second)
cancelFunc()
```
We could have used a timout of course, but this is just an example to show you how you could stop this method.

## Details on the Functions
### CreateAuthSession
A we've seen before this method returns `data, key, session, err`. Here a the causes that can produce an error:

 1. Something is wrong with your gorilla session store.
 2. Something is wrong with your random engine, i.e. we can't generate a suitable random key. If something like this happens something is really broken and you shouldn't continue.
 3. The underlying storage returned an error, for example an insert on your database failed.

This method returns `nil, "", nil, err`  with `err != nil` if something is wrong (probably a `session != nil`, but this should simply be considered as a failure in any case).
If everything was fine it returns nil as an error.

## ValidateSession
