# Page Mode

Control which panel viewers show when the document is opened.

Values:

| Value | Meaning |
| --- | --- |
| `UseNone` | no outline, no thumbnails (default) |
| `UseOutlines` | document outline (bookmarks) visible |
| `UseThumbs` | thumbnail images visible |
| `FullScreen` | full-screen, no UI |
| `UseOC` | optional content group panel (PDF 1.5+) |
| `UseAttachments` | attachments panel (PDF 1.6+) |

## Command line

```sh
hspdf pagemode list in.pdf
hspdf pagemode set in.pdf UseOutlines
hspdf pagemode reset in.pdf
cat ebook.pdf | hspdf pagemode set - UseOutlines - > ebook-outlines.pdf
```

## Go API

```go
package main

import (
	"context"

	"github.com/huzpsb/hspdf/pkg/api"
	"github.com/huzpsb/hspdf/pkg/pdfcpu/model"
)

func main() {
	ctx := context.Background()
	conf := model.NewDefaultConfiguration()

	err := api.SetPageModeFile(ctx, "in.pdf", "out.pdf", model.PageModeUseOutlines, conf)
	if err != nil {
		panic(err)
	}

	ss, _ := api.ListPageModeFile(ctx, "in.pdf", conf)
	_ = ss

	_ = api.ResetPageModeFile(ctx, "in.pdf", "out2.pdf", conf)
}
```

Related: [[Page Layout]], [[Viewer Preferences]], [[Bookmarks]].
