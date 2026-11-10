### Custom Error Classes

```typescript
// utils/errors.ts

export class ApiError extends Error {
  constructor(
    public message: string,
    public code: number = 500,
    public fatal: boolean = false,
  ) {
    super(message);
    Object.setPrototypeOf(this, ApiError.prototype);
    Error.captureStackTrace(this, this.constructor);
  }
}

export class ValidationError extends ApiError {
  constructor(
    message: string,
    public errors?: any[],
  ) {
    super(message, 400);
  }
}

export class NotFoundError extends ApiError {
  constructor(message: string = "Resource not found") {
    super(message, 404);
  }
}

export class UnauthorizedError extends ApiError {
  constructor(message: string = "Unauthorized") {
    super(message, 401);
  }
}

export class ForbiddenError extends ApiError {
  constructor(message: string = "Forbidden") {
    super(message, 403);
  }
}

export class ConflictError extends ApiError {
  constructor(message: string) {
    super(message, 409);
  }
}
```

### Global Error Handler

```typescript
// middleware/error-handler.ts
import { ApiError, ValidationError } from "../utils/errors";
import { logger } from "../utils/logger";
import type { Request, Response, NextFunction } from "express";

const IS_PROD = process.env.NODE_ENV === "production";

export const errorHandler = (err: Error, req: Request, res: Response, next: NextFunction) => {
  // don't leak error details in production
  const message = IS_PROD ? "Internal server error" : err.message;

  if (err instanceof ApiError) {
    return res.status(err.code).json({
      status: "error",
      message,
      ...(err instanceof ValidationError && { errors: err.errors }),
    });
  }

  // Log unexpected errors to default logging channel
  logger.error({
    error: message,
    stack: err.stack,
    url: req.url,
    method: req.method,
  });

  res.status(500).json({
    status: "error",
    message,
  });
};
```
