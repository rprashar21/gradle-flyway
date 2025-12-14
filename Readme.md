# Gradle Database Flyway Project

This project demonstrates how to use Flyway for database migrations with Gradle and PostgreSQL.

## Prerequisites

- Java 17+
- Gradle
- Docker (for PostgreSQL)

## Database Setup

### Start PostgreSQL Container

Run the PostgreSQL database container:

```bash
docker run --name postgres-db \
  -e POSTGRES_USER=user \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=testdb \
  -p 5432:5432 \
  -d postgres:16
```

### Check Container Status

```bash
docker ps
```

## Database Connection Details

- **Host:** localhost
- **Port:** 5432
- **Database:** testdb
- **User:** user
- **Password:** password

## Connecting to Database from Command Line

### Method 1: Using Docker exec (Recommended)

**List all tables:**
```bash
docker exec postgres-db psql -U user -d testdb -c "\dt"
```

**Connect interactively:**
```bash
docker exec -it postgres-db psql -U user -d testdb
```

Once inside the interactive shell, you can run:
- `\dt` - List all tables
- `\dt+` - List tables with additional information
- `\d table_name` - Describe a specific table
- `\l` - List all databases
- `\q` - Quit

**Check tables using SQL:**
```bash
docker exec postgres-db psql -U user -d testdb -c "SELECT table_name FROM information_schema.tables WHERE table_schema = 'public';"
```

### Method 2: Using psql directly (if installed locally)

```bash
psql -h localhost -p 5432 -U user -d testdb
```

## Flyway Configuration

This project uses **both** Flyway plugin and dependency:

### Flyway Plugin (Gradle Tasks)

The Flyway plugin is configured in `build.gradle` and provides Gradle tasks for running migrations:

**Run migrations:**
```bash
./gradlew flywayMigrate
```

**Check migration status:**
```bash
./gradlew flywayInfo
```

**Validate migrations:**
```bash
./gradlew flywayValidate
```

**Clean database (WARNING: drops all objects):**
```bash
./gradlew flywayClean
```

### Flyway Dependency (Programmatic Usage)

The Flyway dependency allows running migrations programmatically in Java code. The `App.java` automatically runs migrations before any database operations.

## Running the Application

### Option 1: Run migrations separately, then the app

```bash
./gradlew flywayMigrate    # Run migrations first
./gradlew run              # Run the application
```

### Option 2: Run migrations and app together

```bash
./gradlew flywayMigrate run
```

### Option 3: Just run the app (migrations run automatically)

```bash
./gradlew run
```

The application will:
1. Automatically run Flyway migrations to create/update the database schema
2. Insert a sample record into the `users` table
3. Query and display all users from the database

## Migration Scripts

Migration scripts are located in: `app/src/main/resources/db/migration/`

Flyway naming convention:
- `V1__create_user_table.sql` - Version 1 migration
- `V2__add_email_column.sql` - Version 2 migration
- etc.

## Project Structure

```
gradle-db-flyway/
├── app/
│   ├── build.gradle          # Gradle configuration with Flyway plugin
│   └── src/
│       └── main/
│           ├── java/
│           │   └── org/example/
│           │       └── App.java    # Main application (runs migrations programmatically)
│           └── resources/
│               └── db/
│                   └── migration/
│                       └── V1__create_user_table.sql
└── Readme.md
```

## Difference Between Flyway Dependency and Plugin

### Dependency (`implementation 'org.flywaydb:flyway-core:10.15.0'`)
- Provides Flyway classes for use in Java code
- Allows programmatic migration execution
- Used when you want to run migrations from within your application

### Plugin (`id 'org.flywaydb.flyway'`)
- Adds Gradle tasks (`flywayMigrate`, `flywayInfo`, etc.)
- Allows running migrations via command line
- Provides configuration block in `build.gradle`
- Used for build-time migration management

### Using Both
This project uses both approaches:
- **Plugin:** For manual migration runs via Gradle tasks
- **Dependency:** For automatic migrations when the application starts

## Troubleshooting

### Database connection issues
- Ensure PostgreSQL container is running: `docker ps`
- Check if port 5432 is available
- Verify connection details match the container configuration

### Migration issues
- Check migration scripts are in `src/main/resources/db/migration/`
- Verify migration file naming follows Flyway conventions
- Use `./gradlew flywayInfo` to check migration status

### Table not found errors
- Ensure migrations have run: `./gradlew flywayMigrate`
- Check database: `docker exec postgres-db psql -U user -d testdb -c "\dt"`
