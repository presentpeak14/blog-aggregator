# Gator

A blog aggregator CLI that fetches and stores RSS feed posts from the web, built with Go and PostgreSQL.

## Prerequisites

- [Go](https://go.dev/dl/) 1.22+
- [PostgreSQL](https://www.postgresql.org/download/) running locally

## Installation

```bash
go install github.com/presentpeak14/blog-aggregator@latest
```

This compiles and installs the `gator` binary to your `$GOPATH/bin`. Make sure that directory is on your `PATH`.

## Configuration

Create a config file at `~/.gatorconfig.json`:

```json
{
  "db_url": "postgres://username:password@localhost:5432/gator?sslmode=disable"
}
```

Replace `username` and `password` with your PostgreSQL credentials. Create the `gator` database first:

```sql
CREATE DATABASE gator;
```

## Usage

### User management

```bash
# Register a new user and set as current
gator register <username>

# Switch to an existing user
gator login <username>

# List all users (* marks the current user)
gator users
```

### Feed management

```bash
# Add a new RSS feed and follow it automatically
gator addfeed "Feed Name" https://example.com/rss

# List all feeds in the database
gator feeds

# Follow an existing feed by URL
gator follow https://example.com/rss

# Unfollow a feed
gator unfollow https://example.com/rss

# List feeds you're following
gator following
```

### Aggregating posts

```bash
# Start the aggregator (fetches feeds on an interval)
gator agg 30s    # every 30 seconds
gator agg 5m     # every 5 minutes

# Browse the latest posts from feeds you follow
gator browse        # shows 2 posts (default)
gator browse 10     # shows 10 posts
```

### Other

```bash
# Reset all users (and cascading data) from the database
gator reset
```
