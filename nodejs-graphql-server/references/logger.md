### Logger definition:

```typescript
import { createLogger, type Logger, type Channel } from "lean-logger";

const logger = createLogger() as Logger & Record<string, Channel>;

logger.dal = logger.getChannel("dal");
logger.http = logger.getChannel("http");
logger.aws = logger.getChannel("aws");

export { logger, type Logger, type Channel };
```
