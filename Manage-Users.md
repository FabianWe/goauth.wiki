Users and information about users (password, Email, whatever) are usually stored in a database, like MySQL or SQLite. goauth Provides you with a general interface for dealing with users and a simple database scheme that you can use or adjust to your own needs.
 

 1. [Short Example](#short-example)
 2. [Supported Databases](#supported-databases)
 3. [The Default User Scheme](#the-default-user-scheme) 
 4. [Password Encryption](#password-encryption) 

## Short Example
```go
db, openErr := sql.Open("sqlite3", "./foo.db")
if openErr != nil {
		log.Fatal(openErr)
}
handler := goauth.NewSQLite3UserHandler(db, nil)
// initialize the database
initErr := h.Init()
if initErr != nil {
	log.Fatal("Error creating table: ", initErr)
}
_, insertErr := h.Insert("username", "Firstname", "Lastname", "example@example.org", []byte("user password"))
if insertErr != nil {
	log.Fatal("Can't create user: ", insertErr)
}
id, checkErr := h.Validate("username", []byte("password to check"))
if checkErr != nil {
	log.Fatal("Error checking password: ", checkErr)
}
if id == goauth.NoUserID {
	fmt.Println("Login failed")
} else {
	fmt.Println("Login successfull, user has id", id)
}
```

This example shows you the basic features to create a database, add a user and validate a user password. We will now explain some of the code details:
First we initialize a handler to handle our user management. There is a general interface for all such handlers called [User Handler](https://godoc.org/github.com/FabianWe/goauth#UserHandler). It defines three methods:

 - Init initialize the storage. Call this time every time when you start your application, all implementations should take care that multiple calls don't produce an error, for example with `CREATE TABLE IF NOT EXISTS` in SQL.
 - Insert: Insert a new user, you can see the arguments above. This method returns `NoUserID` and an error `err != nil` if any error occurred. If the insert took place it always returns an error `err == nil`. However it can return nil as an error and `NoUserID`, in this case the database doesn't support an immediate lookup for the newly inserted id (sqlite3 and MySQL seem to support this though). Note that an error is also raised if the username is already in use (must be unique).
 - Validate(username, pwToCheck): Returns the userid and an error. If `err != nil` you should always consider the lookup as a failure. You can, if you want, first check if the error was that there is no user with that name by checking if `err == ErrUserNotFound`. Otherwise something else was wrong. The userid is either the valid id stored in the database or `NoUserID` if the passwords didn't match.

## Supported Databases
Currently supported are [MySQL](https://github.com/go-sql-driver/mysql), [postgres](https://github.com/lib/pq) and [sqlite3](https://github.com/mattn/go-sqlite3) and redis. But note that sqlite is really slow with this stuff, especially if you have multiple sessions! To use MySQL instead of sqlite3 in the above example simply change the following lines:
```go
db, openErr := sql.Open("mysql", "<YourConnectionInformation>")
[...]
handler := goauth.NewMySQLUserHandler(db, nil)
```
and to use postgres:
```go
db, openErr := sql.Open("postgres", "<YourConnectionInformation>")
[...]
handler := goauth.NewPostgresUserHandler(db, nil)
```

## The Default User Scheme
The default scheme created by the Init function looks like this in SQL syntax:
```sql
CREATE TABLE IF NOT EXISTS users (
	id SERIAL,
	username VARCHAR(150) NOT NULL,
	first_name VARCHAR(30) NOT NULL,
	last_name VARCHAR(30) NOT NULL,
	email VARCHAR(254),
	password CHAR(<YOURPASSWORDLENGTH>),
	is_active BOOL,
	last_login DATETIME,
	PRIMARY KEY(id),
	UNIQUE(username)
);
```
If you want to use your own scheme and not this one simply create your own instance of [SQLUserQueries](https://godoc.org/github.com/FabianWe/goauth#SQLUserQueries). You could create your own query type by simply initializing it to for example [MySQLUserQueries](https://godoc.org/github.com/FabianWe/goauth#MySQLUserQueries) and then setting the `InitQuery` to whatever your desired table is. The sqlite3 implementation actually does this because all the other operations look the same, so you could look at the code for an example.

It's just important that you leave username and password as they are, they're needed later. Also you can't use the `Insert` function any more because it relies on the default scheme, you have to write your own version. If you don't have that or want to use something that is not the username for identification you have to update the `Validate` and `UpdatePassword` functions as well. In this case it's maybe the best to understand the existing code.

If you follow this approach you have to call [NewSQLUserHandler](https://godoc.org/github.com/FabianWe/goauth#NewSQLUserHandler) with your new `MySQLQueries` instance. 

The default implementation will create a new user with `is_active` set to `true` and `last_login` to the current time, even if he/she didn't login yet. Store time values always in UTC and then convert it to the user timezone if required, you can simply use [CurrentTime](https://godoc.org/github.com/FabianWe/goauth#CurrentTime) for the current time in UTC.

## Update a User Password
To update the password for a given username use `UpdatePassword(username string, plainPW []byte)`. This method will not return an error if the username was not found in the database!

## Get Information About a User and Delete a User
The function `ListUsers` can be used to list all users and return the ids and usernames. It relies on a fraction of the default scheme: The field id (some uint) and username (string) must be present.
Added in version v0.4

The function `GetUserName` can be used to get the username for a given id. It relies again on id and username as in the default scheme. 
Added in version v0.4

The function `DeleteUser` deletes a user with the given username. If the user didn't exist no error is returned.
Added in version v0.4

To get the information for a user given the username in the default scheme use `GetUserBaseInfo`.
Added in version v0.5

If you have some special configuration to handle DATETIME fields in your SQL database you must update the `TimeFromScanType` function on your SQLHandler, read the Session site for more explanation.

## Password Encryption
The second argument we used in our short example to create a new handler was `nil`. This implies that we want to use the default password encryption which is [bcrypt](https://godoc.org/golang.org/x/crypto/bcrypt) with a cost factor of 13. You could also use your own encryption algorithm (though bcrypt should be very good). Just implement your own [PasswordHandler](https://godoc.org/github.com/FabianWe/goauth#PasswordHandler). You can also use bcrypt with a different cost factor, just create one with [NewBcryptHandler](https://godoc.org/github.com/FabianWe/goauth#NewBcryptHandler). The bcrypt function supports cost values between 4 and 31. The higher the better, but note that the computation time increases very much. 13 should be good.

## Using scrypt
There is also an implementation of `PasswordHandler` that uses scrypt: [ScryptHandler](https://godoc.org/github.com/FabianWe/goauth#ScryptHandler). It is implemented with [elithrar/simple-scrypt](https://github.com/elithrar/simple-scrypt) that itself uses [scrypt](https://godoc.org/golang.org/x/crypto/scrypt). To create it with default parameters simply use 
```go
pwHandler := goauth.NewScryptHandler(nil)
```
Note that this will not use the default parameters from `simple-scrypt` but something more secure. You could of course also use the default ones from there with
```go
pwHandler := goauth.NewScryptHandler(&scrypt.DefaultParams)
```
Or you can create your own [Parameters](https://godoc.org/github.com/elithrar/simple-scrypt#Params) instance. The defaults we use here are:
```go
scrypt.Params{N: 32768, R: 8, P: 2, SaltLen: 16, DKLen: 32}
```
This is more RAM and time expensive than the other defaults.