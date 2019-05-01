## Check for specific package related errors:
Define an error value in a library

```go
package fruits

var NoMorePumpkins = errors.New("No more pumpkins")
```

Do not create errors with `errors.New` anywhere in the code but return the predefined value whenever error occurs and then you can do the following:

```go
package shop

if err == fruits.NoMorePumpkins {
     ...
}
```