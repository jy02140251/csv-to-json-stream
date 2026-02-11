# CSV to JSON Stream

Stream large CSV files to JSON efficiently.

## Installation

```bash
npm install csv-to-json-stream
```

## Quick Start

```typescript
import { csvToJson, csvToJsonStream } from 'csv-to-json-stream';

// Simple conversion
const data = await csvToJson('data.csv');

// Streaming (memory efficient)
const stream = csvToJsonStream('large-file.csv');

for await (const row of stream) {
  await processRow(row);
}
```

## Options

```typescript
csvToJson('data.csv', {
  delimiter: ',',
  headers: true, // First row as headers
  skipEmpty: true,
  transform: (row) => ({
    ...row,
    id: parseInt(row.id),
    date: new Date(row.date),
  }),
  onProgress: (processed, total) => {
    console.log(`${processed}/${total}`);
  },
  onError: (error, row, index) => {
    console.error(`Error at row ${index}:`, error);
    return 'skip'; // or 'abort'
  },
});
```

## CLI

```bash
# Convert file
csv2json input.csv output.json

# With options
csv2json input.csv output.json --delimiter ";" --pretty
```

## Features

- Memory-efficient streaming
- Progress tracking
- Error recovery
- Custom transforms
- Type coercion
- Large file support (tested with 10GB+)

## License

MIT