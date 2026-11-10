### Repository Layer:

#### User Repository (DAL)

```typescript
// types/user.ts

export interface User {
  id: number;
  email: string;
  username: string;
  firstName?: string;
  lastName?: string;
  password: string;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
  lastLogin: Date;
}

export interface CreateUserInput {
  email: string;
  username: string;
  firstName?: string;
  lastName?: string;
  password: string;
}

export interface UpdateUserInput {
  email?: string;
  username?: string;
  firstName?: string;
  lastName?: string;
  isActive?: boolean;
}
```

```typescript
// dal/user.dal.ts
import type { Sql } from 'postgres'
import type {
  User,
  CreateUserInput,
  UpdateUserInput,
} from '../types/user.ts'

//  ---------------------------------
export class UserDAL {
  private sql: Sql

  constructor(sql: Sql) {
    this.sql = sql
  }

  /**
   * Find user by ID
   */
  async findById(id: number): Promise<User | null> {
    const [user] = await this.sql<User[]>`
      SELECT * FROM users WHERE id = ${id}
    `
    return user || null
  }

  /**
   * Find user by email
   */
  async findByEmail(email: string): Promise<User | null> {
    const [user] = await this.sql<User[]>`
      SELECT * FROM users WHERE email = ${email}
    `
    return user || null
  }

  /**
   * Find user by username
   */
  async findByUsername(username: string): Promise<User | null> {
    const [user] = await this.sql<User[]>`
      SELECT * FROM users WHERE username = ${username}
    `
    return user || null
  }

  /**
   * Get all users with pagination
   */
  async findAll(limit = 50, offset = 0): Promise<User[]> {
    return this.sql<User[]>`
      SELECT * FROM users
      ORDER BY created_at DESC
      LIMIT ${limit} OFFSET ${offset}
    `
  }

  /**
   * Create a new user
   */
  async create(data: CreateUserInput): Promise<User> {
    const [user] = await this.sql<User[]>`
      INSERT INTO users ${this.sql(data)}
      RETURNING *
    `
    return user
  }

  /**
   * Update user by ID
   */
  async update(id: number, data: UpdateUserInput): Promise<User | null> {
    const [user] = await this.sql<User[]>`
      UPDATE users
      SET ${this.sql(data)}, updated_at = NOW()
      WHERE id = ${id}
      RETURNING *
    `
    return user || null
  }

  /**
   * Delete user by ID
   */
  async delete(id: number): Promise<boolean> {
    const result = await this.sql`
      DELETE FROM users WHERE id = ${id}
    `
    return result.count > 0
  }

  /**
   * Count total users
   */
  async count(): Promise<number> {
    const [{ count }] = await this.sql<[{ count: number }]>`
      SELECT COUNT(*)::int as count FROM users
    `
    return count
  }

  /**
   * Check if email exists
   */
  async emailExists(email: string, excludeId?: number): Promise<boolean> {
    const query = excludeId
      ? this
          .sql`SELECT 1 FROM users WHERE email = ${email} AND id != ${excludeId}`
      : this.sql`SELECT 1 FROM users WHERE email = ${email}`

    const result = await query
    return result.length > 0
  }

  /**
   * Search users by name or email
   */
  async search(searchTerm: string, limit = 20): Promise<User[]> {
    const pattern = `%${searchTerm}%`
    return this.sql<User[]>`
      SELECT * FROM users
      WHERE
        email ILIKE ${pattern} OR
        username ILIKE ${pattern} OR
        first_name ILIKE ${pattern} OR
        last_name ILIKE ${pattern}
      LIMIT ${limit}
    `
  }
}
```

#### Database Schema (Migration)

```sql
-- migrations/001_create_users_table.sql
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(100) UNIQUE NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  password VARCHAR(255) NOT NULL,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_created_at ON users(created_at);
```

#### Usage Example

```typescript
// Example: Using the UserDAL
import { PostgresClient, UserDAL } from "@forqueta/dal";

const dbClient = await PostgresClient.getInstance();
const sql = dbClient.getSQL();
const userRepo = new UserDAL(sql);

// Create a user
const newUser = await userRepo.create({
  email: "john@example.com",
  username: "johndoe",
  firstName: "John",
  lastName: "Doe",
  password: "hashed_password_here",
});

// Find by email
const user = await userRepo.findByEmail("john@example.com");

// Update user
if (user) {
  await userRepo.update(user.id, {
    firstName: "Jonathan",
  });
}

// Search users
const results = await userRepo.search("john");

// Using transactions
await sql.begin(async (tx) => {
  await tx`UPDATE users SET is_active = false WHERE id = 1`;
  await tx`INSERT INTO audit_log ${tx({ action: "user_deactivated", user_id: 1 })}`;
});
```
