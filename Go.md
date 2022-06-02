## Gmail SMTP

```go
package main

import (
	"log"
	"gopkg.in/gomail.v2"
)

func main() {
	msg := gomail.NewMessage()
	msg.SetHeader("From", "Go <kdevkr@gmail.com>")
	msg.SetHeader("To", "Mambo <kdevkr@gmail.com>")
	msg.SetHeader("Subject", "Hello!")
	msg.SetBody("text/html", "Hello World!")

	dialer := gomail.NewDialer("smtp.gmail.com", 587, "kdevkr@gmail.com", "$APP_PASS")

	if err := dialer.DialAndSend(msg); err != nil {
		log.Fatal(err)
	}
	log.Println("Done!")
}

```
