The [`imap.CharsetReader`](https://godoc.org/github.com/emersion/go-imap#CharsetReader) variable can be set by end users to parse charsets other than `us-ascii` and `utf-8`.

For instance, [`go-message`](https://github.com/emersion/go-message)'s [`charset.Reader`](https://godoc.org/github.com/emersion/go-message/charset#Reader) (which supports all common encodings) can be used:

```go
import (
	"github.com/emersion/go-imap"
	"github.com/emersion/go-message/charset"
)

imap.CharsetReader = charset.Reader
```
