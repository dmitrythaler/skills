# Cookie-Based Authentication

Single httpOnly encrypted cookie with server-side conditional refresh. No client-side token management.

## Auth Token Utility

```typescript
// utils/auth-token.ts
import crypto from "node:crypto";
import { UnauthorizedError } from "./errors.js";
import { logger } from "./logger.js";

//  ---------------------------------
const {
  TOKEN_SECRET,
  TOKEN_COOKIE_NAME = "auth",
  TOKEN_REVOCATION_WINDOW_MS = "900000", // 15 minutes
} = process.env;

if (!TOKEN_SECRET || TOKEN_SECRET.length < 32) {
  throw new Error("TOKEN_SECRET must be set and at least 32 characters");
}

const ALGORITHM = "aes-256-gcm";
const KEY = crypto.scryptSync(TOKEN_SECRET, "salt", 32);
const REVOCATION_WINDOW = Number(TOKEN_REVOCATION_WINDOW_MS);

export interface TokenPayload {
  userId: number;
  email: string;
  roles: string[];
  issuedAt: number;
}

/**
 * Encrypt and sign a token payload into an opaque string
 */
export function encryptToken(payload: TokenPayload): string {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(ALGORITHM, KEY, iv);

  const json = JSON.stringify(payload);
  const encrypted = Buffer.concat([cipher.update(json, "utf8"), cipher.final()]);
  const authTag = cipher.getAuthTag();

  // iv:authTag:ciphertext — all base64url
  return [
    iv.toString("base64url"),
    authTag.toString("base64url"),
    encrypted.toString("base64url"),
  ].join(".");
}

/**
 * Decrypt and verify a token string back into a payload.
 * Throws UnauthorizedError on any failure.
 */
export function decryptToken(token: string): TokenPayload {
  try {
    const [ivB64, tagB64, dataB64] = token.split(".");
    const iv = Buffer.from(ivB64, "base64url");
    const authTag = Buffer.from(tagB64, "base64url");
    const encrypted = Buffer.from(dataB64, "base64url");

    const decipher = crypto.createDecipheriv(ALGORITHM, KEY, iv);
    decipher.setAuthTag(authTag);

    const decrypted = Buffer.concat([decipher.update(encrypted), decipher.final()]);
    return JSON.parse(decrypted.toString("utf8"));
  } catch {
    throw new UnauthorizedError("Invalid auth token");
  }
}

/**
 * Check whether the token is old enough to warrant a refresh
 */
export function needsRefresh(payload: TokenPayload): boolean {
  return Date.now() - payload.issuedAt > REVOCATION_WINDOW;
}
```

## Auth Middleware

```typescript
// middleware/auth.middleware.ts
import type { Request, Response, NextFunction } from "express";
import {
  decryptToken,
  encryptToken,
  needsRefresh,
  type TokenPayload,
} from "../utils/auth-token.js";
import { UnauthorizedError } from "../utils/errors.js";
import { logger } from "../utils/logger.js";

const { TOKEN_COOKIE_NAME = "auth" } = process.env;

declare global {
  namespace Express {
    interface Request {
      user?: TokenPayload;
    }
  }
}

/**
 * Authenticates the request by decrypting the auth cookie.
 * When the token is past the revocation window, refreshes it:
 *   - re-validates the user against the DB (ban check, role sync)
 *   - issues a fresh cookie
 *
 * The `resolveUser` callback is called only on refresh — provide a function
 * that fetches the current user state from the DB.
 */
export const authenticate = (
  resolveUser: (
    userId: number,
  ) => Promise<{ email: string; roles: string[]; isActive: boolean } | null>,
) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      const token = req.cookies?.[TOKEN_COOKIE_NAME];
      if (!token) {
        throw new UnauthorizedError("No auth token");
      }

      const payload = decryptToken(token);

      if (needsRefresh(payload)) {
        // hit the DB to check bans, role changes, etc.
        const user = await resolveUser(payload.userId);
        if (!user || !user.isActive) {
          // clear the stale cookie
          res.clearCookie(TOKEN_COOKIE_NAME);
          throw new UnauthorizedError("Account deactivated");
        }

        // re-issue with fresh data
        const refreshed: TokenPayload = {
          userId: payload.userId,
          email: user.email,
          roles: user.roles,
          issuedAt: Date.now(),
        };
        setAuthCookie(res, refreshed);
        req.user = refreshed;
        logger.http.debug(`Token refreshed for user ${payload.userId}`);
      } else {
        req.user = payload;
      }

      next();
    } catch (error) {
      next(error);
    }
  };
};

/**
 * Sets the encrypted auth cookie on the response.
 * Used by both the login flow and the refresh logic.
 */
export function setAuthCookie(res: Response, payload: TokenPayload): void {
  const token = encryptToken(payload);
  res.cookie(TOKEN_COOKIE_NAME, token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "strict",
    path: "/",
    // match cookie lifetime to a reasonable session length
    maxAge: 24 * 3_600_000, // 1 day
  });
}
```

## Login Flow (Service)

```typescript
// services/auth.service.ts
import bcrypt from "bcrypt";
import type { Response } from "express";

import { UserDAL } from "../dal/user.dal.js";
import { UnauthorizedError, ConflictError } from "../utils/errors.js";
import { setAuthCookie, type TokenPayload } from "../middleware/auth.middleware.js";

export class AuthService {
  constructor(private userDAL: UserDAL) {}

  async login(email: string, password: string, res: Response) {
    const user = await this.userDAL.findByEmail(email);
    if (!user) {
      throw new UnauthorizedError("Invalid credentials");
    }

    const isValid = await bcrypt.compare(password, user.password);
    if (!isValid) {
      throw new UnauthorizedError("Invalid credentials");
    }

    const payload: TokenPayload = {
      userId: user.id,
      email: user.email,
      roles: [], // populate from DB as needed
      issuedAt: Date.now(),
    };
    setAuthCookie(res, payload);

    return {
      id: user.id,
      email: user.email,
      username: user.username,
    };
  }

  async logout(res: Response) {
    const { TOKEN_COOKIE_NAME = "auth" } = process.env;
    res.clearCookie(TOKEN_COOKIE_NAME);
  }
}
```

## /me Endpoint

```typescript
// resolver or route handler
// Returns the current user info from the token — no DB hit
app.get("/me", authenticate(resolveUser), (req, res) => {
  const { userId, email, roles } = req.user!;
  res.json({ userId, email, roles });
});
```

## Environment Variables

```env
TOKEN_SECRET=your-secret-key-at-least-32-chars-long
TOKEN_COOKIE_NAME=auth
TOKEN_REVOCATION_WINDOW_MS=900000
```

## How It Works

1. **Login** — server validates credentials, creates `TokenPayload`, encrypts it, sets httpOnly cookie
2. **Every request** — middleware decrypts cookie, attaches `req.user`
3. **Every ~15 min** (configurable via `TOKEN_REVOCATION_WINDOW_MS`) — middleware hits DB to check if user is still active, syncs roles, issues a fresh cookie
4. **Logout** — server clears the cookie
5. **Frontend** — calls `/me` to get user info, no second cookie needed
