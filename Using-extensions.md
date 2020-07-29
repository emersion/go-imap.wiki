## Using client extensions

Most client extensions expose a custom client implementing additional functions. A convenient way to use them is to create a custom client struct that contains all enabled extensions. For instance, to use the IDLE extension:

```go
type IMAPClient struct {
	*client.Client
	*idle.IdleClient
}

func NewIMAPClient(c *imap.Client) *IMAPClient {
	return &IMAPClient{
		c,
		idle.NewClient(c),
	}
}
```

## Using server extensions

```go
s.Enable(idle.NewExtension())
```