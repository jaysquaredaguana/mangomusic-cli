# MangoMusic CLI

MangoMusic CLI is a Java console application for exploring a MySQL music-streaming
dataset. It provides interactive searches for artists, albums, users, and listening
history, plus analytics for platform activity, content performance, and user behavior.

## Features

### Search and Queries

- Search artists by name
- View albums by artist
- Look up users by username or email
- View a user's recent listening activity
- Find albums by genre
- Search albums by title

### Analytics Reports

- Daily active users
- Monthly active users by country
- User growth by month
- Top albums for the current month
- Genre popularity
- Top artists by play count
- Album completion rates
- Seven-day user retention
- Listening by subscription type
- Estimated artist revenue
- Churn-risk users

### Special Reports

- **MangoMusic Mapped:** a personalized year-in-review for a user
- **Top Albums:** the 20 albums with the most plays across the dataset

The album leaderboard added in commit `9500c17` groups listening activity by album,
artist, genre, and release year, then ranks it with `COUNT(*)` and limits the result to
20 rows. The CLI displays play count and unique listener count for each album.

## Technology

- Java 17
- Maven
- MySQL 8
- MySQL Connector/J
- Apache Commons DBCP2 connection pooling

The application uses a `BasicDataSource` for database connections and a shared
`DataManager` for DAO access. `PreparedStatement` is used for user-entered values, and
JDBC resources are handled with try-with-resources where applicable.

## Project Structure

```text
mangomusic-cli-broken/
├── db/
│   └── mangomusic_dbdump.sql
├── src/main/java/com/mangomusic/
│   ├── Main.java
│   ├── config/DatabaseConfig.java
│   ├── data/        # JDBC DAOs and connection management
│   ├── models/      # Artists, albums, users, plays, and report rows
│   └── ui/          # Console menus and result formatting
└── pom.xml
```

## Setup

1. Install Java 17, Maven, and MySQL.
2. Create or restore the database:

   ```bash
   mysql -u root -p < mangomusic-cli-broken/db/mangomusic_dbdump.sql
   ```

   The dump creates and selects a database named `mangomusic`.
3. From the repository root, create `application.properties`:

   ```properties
   db.username=your_mysql_username
   db.password=your_mysql_password
   ```

   This file is intentionally ignored by Git.
4. Compile the application:

   ```bash
   cd mangomusic-cli-broken
   mvn compile
   ```
5. Run `com.mangomusic.Main` from an IDE or configure Maven execution for the project.

## Database and JDBC Notes

Search and report methods should keep SQL and data access consistent:

- Use `PreparedStatement` for values supplied by the user.
- Bind each placeholder once, using the placeholder's 1-based index.
- Match `ResultSet` getter methods to actual MySQL column types.
- Use exact result-column labels in `getString()`, `getInt()`, and related calls.
- Map result rows into model objects or `ReportResult` objects.
- Keep `PreparedStatement` and `ResultSet` resources closed with try-with-resources.

Recent implementation fixes include corrected artist-name result labels, matching
integer getters for album and artist IDs, parameter binding for email searches,
try-with-resources for recent-play queries, and prepared statements for genre searches.

## Testing

The repository does not currently contain an automated test suite. Verify database
changes and reports directly in MySQL Workbench:

1. Run the relevant SQL in MySQL.
2. Start the CLI and run the matching report or search.
3. Compare the row counts and values with the MySQL results.

For a `SQLException`, read the complete message before changing code. It may identify
an unknown column, a type mismatch, or invalid SQL syntax.
