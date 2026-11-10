### Express.js + Apollo GraphQL

**Basic Setup:**

```typescript
import express, { type Request, type Response } from "express";
import { ApolloServer } from "@apollo/server";
import { ApolloServerPluginDrainHttpServer } from "@apollo/server/plugin/drainHttpServer";
import { expressMiddleware } from "@as-integrations/express5";
import http from "node:http";
import cors from "cors";
import helmet from "helmet";
import compression from "compression";

import { typeDefs, resolvers } from "./graphql/index.js";
import { logger } from "./utils/logger.js";
import { Readable } from "node:stream";
import { UnauthorizedError } from "./utils/errors.js";
import { getUserInfo, getFileContent, readPackageJson, type Context } from "./utils/core.js";

//  ---------------------------------

const PORT = parseFloat(process.env.PORT || "") || 3001;
const BASE_URL = process.env.BASE_URL || "/";
const NODE_ENV = process.env.NODE_ENV || "development";

const app = express();
const httpServer = http.createServer(app);

// ---------------------------------
// Global Middlewares (order matters!)

// 1. Helmet - Security headers (must configure for GraphQL)
app.use(
  helmet({
    contentSecurityPolicy:
      NODE_ENV === "production"
        ? {
            directives: {
              defaultSrc: ["'self'"],
            },
          }
        : false, // Disable CSP in development for easier debugging (Apollo Studio needs relaxed CSP)
    crossOriginEmbedderPolicy: false, // Required for Apollo Studio
  }),
);

// 2. CORS - Configure allowed origins
const allowedOrigins = process.env.ALLOWED_ORIGINS?.split(",") || [`http://localhost:${PORT}`];
app.use(
  cors({
    origin: (origin, callback) => {
      // Allow requests with no origin (mobile apps, curl, etc.)
      if (!origin) {
        return callback(null, true);
      }

      if (allowedOrigins.includes(origin) || NODE_ENV === "development") {
        callback(null, true);
      } else {
        callback(new UnauthorizedError(`Origin ${origin} not allowed by CORS`));
      }
    },
    credentials: true, // Allow cookies
    methods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    allowedHeaders: ["Content-Type", "Authorization"],
  }),
);

// 3. Compression - Reduce response sizes
app.use(
  compression({
    filter: (req, res) => {
      // Don't compress responses if client doesn't support it
      if (req.headers["x-no-compression"]) {
        return false;
      }
      // Use compression filter
      return compression.filter(req, res);
    },
    level: 6, // Compression level (0-9, 6 is default balance)
    threshold: 1024, // Only compress responses larger than 1KB
  }),
);

// 4. Body parsers
app.use(express.json({ limit: "10mb" })); // Increase if needed for file uploads
app.use(express.urlencoded({ extended: true, limit: "10mb" }));

// server, here we go
//
const server = new ApolloServer<Context>({
  typeDefs,
  resolvers,
  introspection: true,
  // plugins: [ApolloServerPluginDrainHttpServer({ httpServer })],
  plugins: [
    ApolloServerPluginDrainHttpServer({ httpServer }),
    {
      async serverWillStart() {
        return {
          async drainServer() {
            logger.info("🔄 Draining server...");
          },
        };
      },
    },
  ],
});

await server.start();

// ---------------------------------
// Download endpoint (before GraphQL)
app.get(`${BASE_URL}/download/:filename`, async (req, res) => {
  const { filename } = req.params;
  const result: { stream: Readable; size: number; filename: string } =
    await getFileContent(filename);

  if (!result.stream) {
    return res.status(404).json({ error: "File not found" });
  }

  res.setHeader("Content-Type", "application/zip");
  res.setHeader("Content-Disposition", `attachment; filename="${result.filename}"`);
  if (result.size) {
    res.setHeader("Content-Length", result.size);
  }

  result.stream.pipe(res);
});

//

// GraphQL endpoint
app.use(
  `${BASE_URL}/api`,
  // Note: CORS, compression, and body parsing are already applied globally
  expressMiddleware(server, {
    context: async ({ req }: { req: Request; res: Response }): Promise<Context> => {
      const user = getUserInfo(req);
      return { req, user };
    },
  }),
);

// here we go ...
await new Promise<void>((resolve) => {
  httpServer.listen({ port: PORT }, resolve);
});

const { version, subversion, engine } = readPackageJson();
logger.info(`🚀 Service ready at http://localhost:${PORT}${BASE_URL}/api`);
logger.info(
  `📥 Download endpoint available at http://localhost:${PORT}${BASE_URL}/download/:token`,
);
logger.info(`⚙️ Version: ${version || "<empty>"} (${subversion || "<empty subversion>"})`);
logger.info(`⚙️ Port: ${PORT}`);
logger.info(`⚙️ Env: ${NODE_ENV}`);
logger.info(`⚙️ Base URL: "${BASE_URL}"`);

//  ---------------------------------
//  Graceful shutdown handlers

const gracefulShutdown = async (signal: string) => {
  logger.info(`\n${signal} received, shutting down gracefully...`);

  httpServer.close(() => {
    logger.info("✅ HTTP server closed");
  });

  // stop any additional services here, like S3, RabbitMQ etc..
  // await stopSomething()
  // await stopSomethingElse()

  logger.info("✅ Graceful shutdown complete");
  process.exit(0);
};

process.on("SIGTERM", () => gracefulShutdown("SIGTERM"));
process.on("SIGINT", () => gracefulShutdown("SIGINT"));

//  ---------------------------------
//  the last frontier

process.on("unhandledRejection", (reason: unknown): never => {
  if (reason instanceof Error) {
    // Errors does not contain visible properties
    console.error("unhandledRejection", reason.message, reason.stack);
  } else {
    console.error("unhandledRejection", reason);
  }
  process.exit(128);
});

process.on("uncaughtException", (error: Error): void => {
  console.error("uncaughtException", error.message, error.stack);
  process.exit(128);
});
```
