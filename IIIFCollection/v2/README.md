# Presentation 2 Collection mirror

This directory is a generated, Presentation 2-compatible copy of the
collections reachable from `IIIF2Collection.json`. The original collection
files and their URLs remain unchanged.

The mirror changes Collection documents and Collection member references to
Presentation 2 conventions. It does **not** copy, convert, or alter the
Manifest resources linked by those Collections. A referenced Manifest may
use Presentation API 2 or 3; its URL is retained.

## Root URL

```text
https://raw.githubusercontent.com/MehranDHN/IIIFCollection/master/IIIFCollection/v2/IIIF2Collection.json
```

Use this URL as the IIIF content URL in Mirador or another compatible viewer.

## Rebuild and verify

From the repository root, regenerate the mirror after changing source
collections:

```powershell
python IIIFCollection\tools\build_presentation2_mirror.py
python IIIFCollection\tools\build_presentation2_mirror.py --check
```

The builder copies only the collection tree reachable from the original root.
It normalizes each copied Collection's `@id` to its actual mirror URL, rewrites
local nested-Collection links, and leaves external Manifest identifiers
unchanged.
