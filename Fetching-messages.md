You can fetch several message items with `Client.Fetch`:
* `imap.BodyStructureMsgAttr`: the message's body structure
* `imap.EnvelopeMsgAttr`: the message's envelope, containing metadata about the sender, recipients, subjects and so on
* `imap.FlagsMsgAttr`: the message's flags
* A part of the message's body (see below)
* [Other items](https://godoc.org/github.com/emersion/go-imap#BodyMsgAttr)

## Fetching the whole message body

To fetch the whole message body, use `BODY[]`. You can also use the [go-message](https://github.com/emersion/go-message) library to parse the body.

```go
package main

import (
	"io"
	"io/ioutil"
	"log"
	
	"github.com/emersion/go-imap"
	"github.com/emersion/go-imap/client"
	"github.com/emersion/go-message/mail"
)

func main() {
	// Let's assume c is a client
	var c *client.Client

	// Select INBOX
	mbox, err := c.Select("INBOX", false)
	if err != nil {
		log.Fatal(err)
	}

	// Get the last message
	if mbox.Messages == 0 {
		log.Fatal("No message in mailbox")
	}
	seqset := new(imap.SeqSet)
	seqset.AddRange(mbox.Messages, mbox.Messages)

	// Get the whole message body
	attrs := []string{"BODY[]"}

	messages := make(chan *imap.Message, 1)
	go func() {
		if err := c.Fetch(seqset, attrs, messages); err != nil {
			log.Fatal(err)
		}
	}()

	msg := <-messages
	r := msg.GetBody("BODY[]")
	if r == nil {
		log.Fatal("Server didn't returned message body")
	}

	// Create a new mail reader
	mr, err := mail.CreateReader(r)
	if err != nil {
		log.Fatal(err)
	}

	// Print some info about the message
	header := mr.Header
	if date, err := header.Date(); err == nil {
		log.Println("Date:", date)
	}
	if from, err := header.AddressList("From"); err == nil {
		log.Println("From:", from)
	}
	if to, err := header.AddressList("To"); err == nil {
		log.Println("To:", to)
	}
	if subject, err := header.Subject(); err == nil {
		log.Println("Subject:", subject)
	}

	// Process each message's part
	for {
		p, err := mr.NextPart()
		if err == io.EOF {
			break
		} else if err != nil {
			log.Fatal(err)
		}

		switch h := p.Header.(type) {
		case mail.TextHeader:
			// This is the message's text (can be plain-text or HTML)
			b, _ := ioutil.ReadAll(p.Body)
			log.Println("Got text: %v", string(b))
		case mail.AttachmentHeader:
			// This is an attachment
			filename, _ := h.Filename()
			log.Println("Got attachment: %v", filename)
		}
	}
}
```