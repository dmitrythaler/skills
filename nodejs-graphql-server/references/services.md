### Service Layer:

```typescript
// services/user.service.ts
import bcrypt from "bcrypt";

import { UserDAL } from "../dal/user.dal";
import { NotFoundError, ValidationError } from "../utils/errors";
import type { CreateUserInput, UpdateUserInput, User } from "../types/user.types";

export class UserService {
  constructor(private userDAL: UserDAL) {}

  async createUser(userData: CreateUserInput): Promise<Omit<User, "password">> {
    // Validation
    const existingUser = await this.userDAL.findByEmail(userData.email);
    if (existingUser) {
      throw new ValidationError("Email already exists");
    }

    // Hash password
    const hashedPassword = await bcrypt.hash(userData.password, 10);

    // Create user
    const user = await this.userDAL.create({
      ...userData,
      password: hashedPassword,
    });

    // Remove password from response
    const { password, ...userWithoutPassword } = user;
    return userWithoutPassword;
  }

  async getUserById(id: number): Promise<Omit<User, "password">> {
    const user = await this.userDAL.findById(id);
    if (!user) {
      throw new NotFoundError("User not found");
    }
    const { password, ...userWithoutPassword } = user;
    return userWithoutPassword;
  }

  async updateUser(id: number, updates: UpdateUserInput): Promise<Omit<User, "password">> {
    const user = await this.userDAL.update(id, updates);
    if (!user) {
      throw new NotFoundError("User not found");
    }
    const { password, ...userWithoutPassword } = user;
    return userWithoutPassword;
  }

  async deleteUser(id: number): Promise<void> {
    const deleted = await this.userDAL.delete(id);
    if (!deleted) {
      throw new NotFoundError("User not found");
    }
  }
}
```
