# DBSample

A small Android app for practising the **Room** database library in Java.

## What it does

When the app starts, it fills a local database with sample users, posts and comments, runs a few queries, and writes the results to Logcat. The screen itself only has a simple bottom navigation bar.

| Query in `AppDao` | Result |
|---|---|
| `findUserListByPostId` | Users who commented on a post (a join of three tables) |
| `findCommentsByPostId` | Comments on a post |
| `findCommentsByUserId` | Comments written by a user |
| `countCommentsByUserId` | Number of comments by a user |

## Code

All paths are under `app/src/main/java/com/example/amirreza/dbsample/`.

| Path | Content |
|---|---|
| `entity/` | The tables: `User`, `Post`, `Comment` |
| `AppDao.java` | Queries and inserts |
| `AppDatabase.java` | The Room database, as a singleton |
| `utilities/DataGenerator.java` | Sample data |
| `utilities/Logger.java` | Runs the queries and logs the results |

## Run

1. Clone the repository and open it in Android Studio.
2. Let Gradle sync, then run the `app` module on an emulator or phone (Android 4.0.3, API 15, or newer).

This is a 2018 project (Gradle 4.4, Android Gradle Plugin 3.1.3, Support Library 27). A recent Android Studio may need JDK 8 for Gradle, or an upgrade of these versions, before it builds.

To see the results, filter Logcat by the tags `Users`, `Comments` and `Comments number`.

## Known limits

- The sample rows have fixed ids and are inserted at every start, so a second start conflicts with the saved rows. Clear the app's data before you run it again.
- Queries run on the main thread (`allowMainThreadQueries`). That is fine for a sample, not for a real app.
