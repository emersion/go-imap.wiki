## Server

By default, only the `PLAIN` mechanism is enabled.

To enable the obsolete `LOGIN` mechanism (needed for Outlook):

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