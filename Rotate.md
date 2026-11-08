# Rotate

Rotate selected pages clockwise by a multiple of 90 degrees.

## Command line

```
hspdf rotate [-p pageSelection] inFile rotation [outFile]
```

`rotation`: `-180 | -90 | 90 | 180 | 270` (clockwise). Omit `outFile` to overwrite `inFile`.

```sh
hspdf rotate in.pdf 90 out.pdf
hspdf rotate -p odd in.pdf 90                  # classic duplex-scan fix
hspdf rotate -p l in.pdf 270 out.pdf
cat batch.pdf | hspdf rotate -p odd - 90 - > batch-fixed.pdf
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

	err := api.RotateFile(ctx, "in.pdf", "out.pdf", 90, []string{"odd"}, conf)
	if err != nil {
		panic(err)
	}
}
```

Stream variant: `api.Rotate(ctx, rs, w, rotation, selectedPages, conf)`.

> Rotation is applied to the page dictionary (`/Rotate`), not by rewriting content streams — cheap and lossless.
