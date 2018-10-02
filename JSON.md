How to create JSON object:
```GO
package main

import (
	"encoding/json"
	"fmt"
)

func main() {
	data := make(map[string]interface{})
	data["name"] = "John Doe"
	data["title"] = "Front End Developer"
	data["phone"] = map[string]interface{}{
		"mobil":  "123-456-799",
		"office": "964-587-154",
	}
	data["email"] = "hi@example.com"
	jsonData, err := json.Marshal(data)
	if err != nil {
		fmt.Println(err.Error())
		return
	}
	fmt.Println(string(jsonData))
}
```
The result is:
```JSON
{
    "email": "hi@example.com",
    "name": "John Doe",
    "phone": {
        "mobil": "123-456-799",
        "office": "964-587-154"
    },
    "title": "Front End Developer"
}
```