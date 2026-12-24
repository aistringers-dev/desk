# Keep source reports readable when a URL cannot be parsed

## Problem and change
A malformed URL could interrupt the entire check comment. Catch URL parsing errors and render a fixed unavailable label while preserving the other rows.

## Verification
The regression first raised ValueError and now checks the fallback and the following row. All 7 comment tests and 21 relay tests passed locally. No live events, public comments or workflow runs were used for testing.
