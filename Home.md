What a good back end service should have.

# Runtime infrastructure
## Communication
### HTTP API
#### Consistent request & response formats
#### Quality error reporting.
### Messaging API (AMQP)
## Monitoring & debugging
### Log storage
### Log viewer
### Metrics storage
### Metrics viewer
## File storage & CDN
Like AWS S3.
## Workers
Like AMQP message handlers.

## Schedulers

# Deployment
## CI/CD
### Testing
#### Coverage reports
Also block deployments when coverage drops.

### Configuration & secret management
Like Vault.

### Building documentation

# Code
## Abstract
### Unobtrusive infrastructure
### Uses exceptions
### No `null` values (`Null object` pattern)
## Service-driven
## MVC or similar
## Access control