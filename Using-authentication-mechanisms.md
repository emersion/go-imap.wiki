## Client

You can use `Client.Authenticate` to login using an authentication mechanism. You can choose one of the mechanisms defined here: https://godoc.org/github.com/emersion/go-sasl#Client

For example, to use the `OAUTHBEARER` mechanism (needed by Gmail):

```go
import (
	"github.com/emersion/go-imap"
	"github.com/emersion/go-imap/client"
	"github.com/emersion/go-oauthdialog"
	"github.com/emersion/go-sasl"
	"golang.org/x/oauth2"
)

func authenticate(c *client.Client, cfg *oauth2.Config, username string) error {
	if !c.SupportAuth(sasl.OAuthBearer) {
		return errors.New("OAUTHBEARER not supported by the server")
	}
	
	// Ask for the user to login with his Google account
	code, err := oauthdialog.Open(cfg)
	if err != nil {
		return err
	}

	// Get a token from the returned code
	// This token can be saved in a secure store to be reused later
	token, err := cfg.Exchange(oauth2.NoContext, code)
	if err != nil {
		return err
	}

	// Login to the IMAP server with XOAUTH2
	saslClient := sasl.NewOAuthBearerClient(&sasl.OAuthBearerOptions{
	    Username: username,
	    Token: token,
	})
	return c.Authenticate(saslClient)
}
```

## Server

By default, only the `PLAIN` mechanism is enabled. You can enable other mechanisms defined here: https://godoc.org/github.com/emersion/go-sasl#Server

For example, to enable the obsolete `LOGIN` mechanism (needed by Outlook):

```go
import (
	"github.com/emersion/go-imap"
	"github.com/emersion/go-imap/server"
	"github.com/emersion/go-sasl"
)

s.EnableAuth(sasl.Login, func(conn server.Conn) sasl.Server {
	return sasl.NewLoginServer(func(username, password string) error {
		user, err := conn.Server().Backend.Login(username, password)
		if err != nil {
			return err
		}

		ctx := conn.Context()
		ctx.State = imap.AuthenticatedState
		ctx.User = user
		return nil
	})
})
```
