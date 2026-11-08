# Extract Metadata

Export all document metadata: the info dictionary (title, author, subject, keywords, dates, producer), XMP metadata and XML metadata streams. Page selection does not apply — metadata is document-wide.

## Command line

```sh
hspdf extract -m meta in.pdf outDir
```

Writes `<inBase>.xml` (+ XMP if present) into `outDir`.

## Go API

```go
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/huzpsb/hspdf/pkg/api"
	"github.com/huzpsb/hspdf/pkg/pdfcpu"
	"github.com/huzpsb/hspdf/pkg/pdfcpu/model"
)

func main() {
	ctx := context.Background()
	conf := model.NewDefaultConfiguration()

	f, _ := os.Open("in.pdf")
	defer f.Close()

	err := api.ExtractMetadata(ctx, f, func(md pdfcpu.Metadata) error {
		fmt.Println(md.String()) // inspect in code
		return nil
	}, conf)
	if err != nil {
		panic(err)
	}

	// Or to disk
	_ = api.ExtractMetadataFile(ctx, "in.pdf", "./meta", conf)
}
```

Quick summaries without extraction: [[Info]] (`hspdf info`), [[Keywords]], [[Properties]].
