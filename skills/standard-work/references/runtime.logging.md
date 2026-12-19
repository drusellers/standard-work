# Runtime Logging

## Direction

- We use `Serilog` for .NET applications
- We use `pino` for node based applications
- Our goal is to get structured logging rather than plain strings


## Common Requests

- Request logging
    - node: implemented as TanStack Start global request middleware
    - .NET: Serilog has an extension / package for this

## Language Notes

### .NET

### Node

**Current Request Log Shape**

Each request log currently includes these keys:

- `method`: HTTP method (for example `GET`, `POST`)
- `route`: TanStack Start request pathname
- `requestId`: request correlation id (from `x-request-id` or generated UUID)
- `statusCode`: response status code
- `requestSizeBytes`: request `content-length` when available, otherwise `null`
- `responseSizeBytes`: response `content-length` when available, otherwise `null`
- `durationMs`: request duration in milliseconds

The log message is currently formatted as:

- `<METHOD> <ROUTE>`

## Notes

- Request/response size relies on `content-length` headers, so values can be `null` when the header is absent.
- Middleware also writes `x-request-id` to the response so clients can correlate a response with logs.
- This is intentionally minimal and designed to be expanded with additional standard keys over time.
