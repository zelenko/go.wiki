test this code
```go
resp, err := http.Get("http://example.com/")
...
resp, err := http.Post("http://example.com/upload", "image/jpeg", &buf)
...
resp, err := http.PostForm("http://example.com/form",
	url.Values{"key": {"Value"}, "id": {"123"}})

```

update all packages: `go get -u all`

format code: `gofmt -s -w .`

Working on core infrastructure and user facing applications.



[![Twitter](https://img.shields.io/badge/twitter-@BillZelenko-blue.svg?style=flat)](http://twitter.com/billzelenko)
[![Readme Score](http://readme-score-api.herokuapp.com/score.svg?url=zelenko/go)](http://clayallsopp.github.io/readme-score?url=zelenko//go)
[![release](https://img.shields.io/badge/release-v2017--12--04-blue.svg)](http://zelenko.github.io/)
[![mit](https://img.shields.io/github/license/mashape/apistatus.svg?maxAge=2592000)](#)

https://gitmemory.com/zelenko/go

## Tools
* https://repl.it/languages
* [Github ssh setup](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

## VS Code Extensions
* https://github.com/SchoofsKelvin/vscode-sshfs
* https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner
* https://marketplace.visualstudio.com/items?itemName=rokoroku.vscode-theme-darcula
* https://marketplace.visualstudio.com/items?itemName=ms-vscode.Go

## Documentation
* https://zealdocs.org/download.html#windows
* http://devdocs.io/

## Converting stuff
* http://www.catonmat.net/
* https://onlinerandomtools.com/generate-random-password
* https://github.com/yt-dlp/yt-dlp/

## Struct can have blank fields (try in [playground](https://play.golang.org/p/mCo6KTxYd3V))
```go
package main

import "fmt"

func main() {
	for _, book := range []struct {
		title     string
		published uint16
	}{
		{title: "Go Recipes"},  // title only given
		{"Go in Action", 2016}, // title and year given
	} {
		fmt.Printf(book.title+":\t%+v\n", book)
	}
}
// Go Recipes:	{title:Go Recipes published:0}
// Go in Action:	{title:Go in Action published:2016}
```

### Create Presentation (PowerPoint alternative)
`go get golang.org/x/tools/cmd/present`

`go build golang.org/x/tools/cmd/present`

### Validate Input
```go
func validInput(input string) bool {
	switch input {
	case "Option1", "OPtion2", "valid1", "valid2", "valid3":
		return true
	}
	return false
}
```

### AlphaNumeric
```go
func alphaNumeric(input string) string {
	reg, _ := regexp.Compile("[^a-zA-Z0-9]+")
	return reg.ReplaceAllString(input, "")
}
```

### Convert string to uint64
```go
newNumber, err := strconv.ParseUint("100", 10, 64)
```

### Go GUI apps on Windows
- https://github.com/tadvi/winc
- https://golangexample.com/common-library-for-go-gui-apps-on-windows/