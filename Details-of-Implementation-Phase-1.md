# Phase 1: Identity Management Setup - Task By Task Guide

Let's tackle each task in Phase 1 one by one. I'll provide detailed implementation steps for each.

## Task 1: Set Up Prisma and PostgreSQL Locally for Development

### Step 1: Install PostgreSQL

1. Install PostgreSQL on your Ubuntu development machine:
   ```bash
   sudo apt update
   sudo apt install postgresql postgresql-contrib
   ```

2. Start and enable PostgreSQL service:
   ```bash
   sudo systemctl start postgresql
   sudo systemctl enable postgresql
   ```

3. Set up your initial PostgreSQL user and database:
   ```bash
   # Access PostgreSQL command line as postgres user
   sudo -i -u postgres

   # Create a new database user (replace 'myuser' with your preferred username)
   createuser --interactive --pwprompt

   # Create a new database (replace 'identity_db' with your preferred name)
   createdb identity_db -O myuser

   # Exit postgres user shell
   exit
   ```

4. Configure PostgreSQL to allow connections:
   ```bash
   # Edit the PostgreSQL configuration file
   sudo nano /etc/postgresql/*/main/postgresql.conf
   
   # Uncomment and modify the listen_addresses line
   listen_addresses = 'localhost'  # or '*' if you need remote access
   
   # Save and close the file
   
   # Edit the client authentication configuration
   sudo nano /etc/postgresql/*/main/pg_hba.conf
   
   # Add the following line for local connections
   host    identity_db    myuser    127.0.0.1/32    md5
   
   # Save and close the file
   
   # Restart PostgreSQL
   sudo systemctl restart postgresql
   ```

### Step 2: Set Up Your Next.js Project

If you don't already have a Next.js project:

1. Create a new Next.js project:
   ```bash
   npx create-next-app@latest my-identity-app
   cd my-identity-app
   ```

2. Install necessary dependencies:
   ```bash
   npm install prisma @prisma/client aws-sdk
   npm install -D typescript @types/node @types/react
   ```

### Step 3: Initialize Prisma

1. Initialize Prisma in your project:
   ```bash
   npx prisma init
   ```

2. Configure your database connection in the `.env` file:
   ```
   DATABASE_URL="postgresql://myuser:password@localhost:5432/identity_db?schema=public"
   ```

3. Create an initial Prisma schema in `prisma/schema.prisma`:

   ```prisma
   generator client {
     provider = "prisma-client-js"
   }

   datasource db {
     provider = "postgresql"
     url      = env("DATABASE_URL")
   }
   ```

### Step 4: Test Your Setup

1. Create a simple test model in your schema:
   ```prisma
   model TestUser {
     id        String   @id @default(cuid())
     email     String   @unique
     name      String?
     createdAt DateTime @default(now())
   }
   ```

2. Generate Prisma client and run initial migration:
   ```bash
   npx prisma migrate dev --name init
   ```

3. Create a test script to verify your setup (`scripts/test-db.js`):
   ```javascript
   const { PrismaClient } = require('@prisma/client')
   const prisma = new PrismaClient()

   async function main() {
     try {
       // Create a test user
       const user = await prisma.testUser.create({
         data: {
           email: 'test@example.com',
           name: 'Test User',
         },
       })
       console.log('Created test user:', user)

       // Query all users
       const users = await prisma.testUser.findMany()
       console.log('All users:', users)
     } catch (error) {
       console.error('Error:', error)
     } finally {
       await prisma.$disconnect()
     }
   }

   main()
   ```

4. Run the test script:
   ```bash
   node scripts/test-db.js
   ```

If you see your test user being created and retrieved without errors, your basic Prisma and PostgreSQL setup is working correctly!

Let me know when you've completed this first task, and we can proceed to Task 2: "Create initial Prisma schema for user identity".