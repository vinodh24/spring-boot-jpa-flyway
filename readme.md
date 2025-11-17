# Spring Boot + JPA + Flyway — Example Project

This project demonstrates a simple Spring Boot application using Spring Data JPA with Flyway for database migrations.

Quick summary
- Java: 21
- Spring Boot: 3.2.4
- Flyway: 10.x
- Database used in examples: MySQL
- REST endpoint: `GET /api/1.0/movies` (returns all movies)

Checklist (what this README covers)
- Project overview and what Flyway does in this project
- Prerequisites and local DB setup
- How Flyway is configured (Spring properties & Maven plugin)
- Where migration files live and naming conventions
- How to add a migration (step-by-step)
- How to run migrations (via Spring Boot startup and via Maven plugin)
- How to test the app endpoints
- Troubleshooting tips and next steps

1) Project overview

This is a tiny demo application that persists `Movie` and `Actor` entities using JPA. Flyway manages the schema and seed data via SQL migration scripts placed under `src/main/resources/db/migrations`.

When the application starts, Flyway (configured in `application.properties`) runs migrations from the configured locations. The project also includes a Flyway Maven plugin configuration in `pom.xml` so you can run migrations from Maven as well.

2) Key files and locations
- Spring Boot application: `src/main/java/com/vinodh/app/SpringJpaFlywayApplication.java`
- REST controller: `src/main/java/com/vinodh/app/controller/MoviesController.java` (endpoint: `/api/1.0/movies`)
- Entities: `src/main/java/com/vinodh/app/model` (Movie, Actor, ContentRating)
- Repository: `src/main/java/com/vinodh/app/repository/MovieRepository.java`
- Flyway SQL migrations: `src/main/resources/db/migrations`
  - Versioned migrations: V1__, V2__, V3__, ...
  - Repeatable migrations: R__ (e.g., `R__create_replace_movies_view.sql`)
- Spring configuration: `src/main/resources/application.properties`
- Build & Flyway plugin: `pom.xml` (contains `flyway-maven-plugin` configuration)

3) Prerequisites
- Java 21 (or compatible JDK)
- Maven (3.6+)
- MySQL server (or compatible MySQL-compatible database)

4) Database setup (example using MySQL)
Create a database and (optionally) a dedicated user. The project default uses `flyway_demo` and the application properties included in the repository use `root`/`root` as credentials — change these for your environment.

Example SQL (run in MySQL shell or a client):

```sql
CREATE DATABASE IF NOT EXISTS flyway_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
-- optional: create a dedicated user
-- CREATE USER 'flyway_user'@'localhost' IDENTIFIED BY 'some_secure_password';
-- GRANT ALL PRIVILEGES ON flyway_demo.* TO 'flyway_user'@'localhost';
-- FLUSH PRIVILEGES;
```

Update `src/main/resources/application.properties` with your DB connection details if you changed the user/password or DB name.

5) How Flyway is configured in this project
- application.properties (important entries):
  - `spring.flyway.enabled=true` — enable Flyway in Spring Boot startup
  - `spring.flyway.locations=classpath:db/migrations` — folder where SQL migration files are located
  - `spring.flyway.baseline-on-migrate=true` — allow baseline if the DB already contains objects
  - `spring.flyway.validate-on-migrate=true` — validate migrations on startup

- pom.xml contains the `flyway-maven-plugin` configured with the same `locations` and a URL and placeholders for username/password. This lets you run migrations from Maven.

6) Migration files and naming conventions used in this repo
- Versioned migrations: files starting with `V` and a version number, e.g. `V1__add_movies_table.sql`, `V2__add_actor_table.sql`, `V3__add_movie_actor_relations.sql`, `V4__insert_test_data.sql`.
  - Format: V<version>__<description>.sql
  - Flyway runs them in version order (1, 2, 3, ...)
- Repeatable migrations: files starting with `R__`, e.g. `R__create_replace_movies_view.sql`
  - Repeatable migrations run whenever their checksum or content changes (useful for views, functions, etc.)

7) What the included migrations do (quick summary)
- V1__add_movies_table.sql — creates `movie` table
- V2__add_actor_table.sql — creates `actor` table
- V3__add_movie_actor_relations.sql — creates join table `movie_actors` with foreign keys
- V4__insert_test_data.sql — inserts a few movies and actors and links them
- R__create_replace_movies_view.sql — creates a `movie_view` view

8) How to add a new migration (best practice)
1. Create a new SQL file under `src/main/resources/db/migrations`.
2. Use the next version number for versioned migrations (e.g. `V5__add_new_column_to_movie.sql`) or `R__` for repeatable migrations.
3. Keep each migration focused, deterministic, and idempotent where possible.
4. Commit the migration file to source control.
5. Run the application (or the Flyway plugin) to apply the migration.

Example: Add a column `duration` to `movie`:
- Create `src/main/resources/db/migrations/V5__add_duration_to_movie.sql` with:

```sql
ALTER TABLE movie ADD COLUMN duration INT DEFAULT NULL;
```

9) Running migrations

A) Via Spring Boot application startup (recommended for development):
- When `spring.flyway.enabled=true`, Flyway runs automatically on application start.
- Start the app with Maven:

```powershell
mvn spring-boot:run
```

Or build and run the jar:

```powershell
mvn -DskipTests package
java -jar target/spring-boot-jpa-flyway-0.0.1-SNAPSHOT.jar
```

B) Via the Flyway Maven plugin (useful for CI or running migrations separately):
- Update the credentials in `pom.xml` properties (or pass them on the command line) and run:

```powershell
mvn org.flywaydb:flyway-maven-plugin:migrate -Ddatabase.username=root -Ddatabase.password=root
```

10) Verify applied migrations
- Flyway creates a table called `flyway_schema_history` in the target database. Inspect it to see applied migrations and checksums.

11) Test the REST endpoint
After the application is running (defaults in `application.properties` set server port to `8789`), call the movies endpoint:

```powershell
curl http://localhost:8789/api/1.0/movies
```

You should get JSON with the movies inserted via migration V4.

12) Common troubleshooting
- Flyway fails with `ValidateException`: means migration files on disk differ from what was applied. Fix by correcting the SQL, then either create a new migration to adjust schema or repair the schema history (use Flyway `repair` carefully).
- `Communications link failure` or similar: verify MySQL server is running and credentials/URL are correct in `application.properties`.
- If DB already had objects and Flyway complains on baseline: `spring.flyway.baseline-on-migrate=true` helps, but understand baseline semantics before using in production.

13) Backing out / rollbacks
Flyway does not provide automatic rollbacks of versioned migrations. To undo a change, you must provide a new migration that reverts the change (for example `V6__remove_bad_column.sql` that drops the column). For development-only scenarios you can drop the DB and re-run migrations.

14) Good practices
- Keep SQL migrations in source control and code review them like code.
- Prefer small, focused migrations.
- Add repeatable migrations for database views or complex objects that you want to keep in sync with code.
- Use checksums/validate-on-migrate to detect drift.

15) Next steps / improvements
- Add integration tests that run migrations before tests (Flyway can run in test profile).
- Use environment-specific property files or CI secrets to manage DB credentials.
- Add more REST endpoints and DTOs to exercise relations (actors per movie, etc.).

Contact / Notes
- The project currently uses `src/main/resources/application.properties` with example DB settings. Change these to match your environment.

End of README

