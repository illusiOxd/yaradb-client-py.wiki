# YaraDB Python Client - Complete Documentation

---

📖 Table of Contents

[Home](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#home) - Introduction and overview
[Installation](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#installation) - How to install the client
[Quick Start](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#quick-start) - Get started in 5 minutes
[API Reference](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#api-reference) - Complete method documentation
[Error Handling](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#error-handling) - Exception types and handling
[Advanced Usage](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#advanced-usage) - OCC patterns and batch operations
[Best Practices](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#best-practices) - Tips for production use
[Examples](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#examples) - Real-world use cases
[Troubleshooting](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#troubleshooting) - Common issues and solutions
[Contributing](https://github.com/illusiOxd/yaradb-client-py/wiki/YaraDB-Client-documentation/_edit#contributing) - How to contribute to the project

---

## Home

### Welcome to YaraDB Python Client Documentation

The **yaradb-client** is the official Python client for [[YaraDB](https://github.com/illusiOxd/yaradb)](https://github.com/illusiOxd/yaradb) - an intelligent, in-memory-first Document Database with WAL persistence.

#### Why Use This Client?

Instead of manually crafting HTTP requests:

```python
# ❌ Manual approach
import requests
resp = requests.post(
    "http://localhost:8000/document/create",
    json={"name": "user", "body": {"username": "alice"}}
)
doc_id = resp.json()["_id"]
```

Use the clean, Pythonic API:

```python
# ✅ With yaradb-client
from yaradb_client import YaraClient

client = YaraClient("http://localhost:8000")
doc = client.create(name="user", body={"username": "alice"})
```

#### Key Features

- 🐍 **Pythonic API** - Intuitive method names and arguments
- 🔒 **Optimistic Locking** - Built-in version control
- 🎯 **Type Hints** - Full IDE autocomplete support
- 🛡️ **Error Handling** - Custom exceptions for different error types
- ⚡ **Fast** - Minimal overhead over raw HTTP
- 🌐 **Cross-Platform** - Works on Linux, macOS, Windows

#### Requirements

- Python 3.8+
- YaraDB Server running (v2.0.0+)
- `requests` library (auto-installed)

---

## Installation

### Using pip (Recommended)

```bash
pip install yaradb-client
```

### From Source

```bash
git clone https://github.com/illusiOxd/yaradb-client-py.git
cd yaradb-client-py
pip install -e .
```

### Verify Installation

```python
from yaradb_client import YaraClient
print(YaraClient.__doc__)
```

### Starting YaraDB Server

Before using the client, you need a running YaraDB server:

**Linux / macOS:**
```bash
docker run -d -p 8000:8000 \
  -v $(pwd)/yaradb_data:/data \
  -e DATA_DIR=/data \
  --name yaradb_server \
  ashfromsky/yaradb:latest
```

**Windows (PowerShell):**
```powershell
docker run -d -p 8000:8000 -v ${PWD}/yaradb_data:/data -e DATA_DIR=/data --name yaradb_server ashfromsky/yaradb:latest
```

**Verify server is running:**
```bash
curl http://localhost:8000/ping
# Expected: {"status":"alive"}
```

---

## Quick Start

### Basic Usage

```python
from yaradb_client import YaraClient

# 1. Connect to server
client = YaraClient("http://localhost:8000")

# 2. Check connection
if not client.ping():
    print("Server is offline!")
    exit(1)

# 3. Create a document
doc = client.create(
    name="user",
    body={
        "username": "alice",
        "email": "alice@example.com",
        "level": 1
    }
)
print(f"Created: {doc['_id']}")

# 4. Get document by ID
user = client.get(doc["_id"])
print(f"Username: {user['body']['username']}")

# 5. Update document (with version check)
updated = client.update(
    doc_id=doc["_id"],
    version=doc["version"],
    body={
        "username": "alice",
        "email": "alice@example.com",
        "level": 2  # Level up!
    }
)
print(f"New version: {updated['version']}")

# 6. Find documents
level_2_users = client.find({"level": 2})
print(f"Found {len(level_2_users)} users")

# 7. Archive (soft delete)
archived = client.archive(doc["_id"])
print(f"Archived at: {archived['archived_at']}")
```

### 5-Minute Tutorial

#### Step 1: Installation and Setup

```bash
# Install client
pip install yaradb-client

# Start server
docker run -d -p 8000:8000 ashfromsky/yaradb:latest
```

#### Step 2: Create Your First Document

```python
from yaradb_client import YaraClient

client = YaraClient("http://localhost:8000")

# Create a blog post
post = client.create(
    name="blog_post",
    body={
        "title": "My First Post",
        "content": "Hello, YaraDB!",
        "author": "alice",
        "tags": ["tutorial", "database"]
    }
)

print(f"Post ID: {post['_id']}")
print(f"Version: {post['version']}")
```

#### Step 3: Read and Update

```python
# Get the post
post = client.get(post["_id"])
print(f"Title: {post['body']['title']}")

# Update the post
updated_post = client.update(
    doc_id=post["_id"],
    version=post["version"],
    body={
        "title": "My Updated Post",
        "content": "Hello, YaraDB! This is updated.",
        "author": "alice",
        "tags": ["tutorial", "database", "updated"]
    }
)

print(f"New version: {updated_post['version']}")
```

#### Step 4: Search and Archive

```python
# Find all posts by alice
alice_posts = client.find({"author": "alice"})
print(f"Alice has {len(alice_posts)} posts")

# Archive the post
archived = client.archive(post["_id"])
print(f"Post archived at: {archived['archived_at']}")

# Try to get archived post (returns None)
result = client.get(post["_id"])
# Raises YaraNotFoundError
```

---

## API Reference

### YaraClient Class

```python
class YaraClient:
    def __init__(self, host: str = "http://127.0.0.1:8000")
```

Main client class for interacting with YaraDB.

**Parameters:**
- `host` (str): Base URL of YaraDB server. Default: `"http://127.0.0.1:8000"`

**Example:**
```python
client = YaraClient("http://localhost:8000")
```

---

### Methods

#### `ping() -> bool`

Check if the server is alive and responding.

**Returns:** `bool` - `True` if server is online, `False` otherwise

**Example:**
```python
if client.ping():
    print("Server is online!")
else:
    print("Server is offline!")
```

**Use Cases:**
- Health checks before operations
- Monitoring server availability
- Startup validation

---

#### `create(name: str, body: dict) -> dict`

Create a new document in the database.

**Parameters:**
- `name` (str): Document type/name identifier
- `body` (dict): Document data (any JSON-serializable dict)

**Returns:** `dict` - Created document with metadata

**Response Structure:**
```python
{
    "_id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "user",
    "body": {"username": "alice", "level": 1},
    "body_hash": "abc123...",
    "created_at": "2025-11-04T10:00:00Z",
    "updated_at": None,
    "version": 1,
    "archived_at": None
}
```

**Example:**
```python
# Create a user
user = client.create(
    name="user",
    body={"username": "bob", "email": "bob@example.com"}
)

# Create a product
product = client.create(
    name="product",
    body={
        "name": "Laptop",
        "price": 999.99,
        "stock": 50
    }
)
```

**Raises:**
- `YaraBadRequestError` - Invalid body data
- `YaraConnectionError` - Cannot connect to server

---

#### `get(doc_id: Union[str, uuid.UUID]) -> dict`

Retrieve a document by its ID.

**Parameters:**
- `doc_id` (str | UUID): Document ID to retrieve

**Returns:** `dict` - Document data

**Example:**
```python
# Using string ID
doc = client.get("550e8400-e29b-41d4-a716-446655440000")

# Using UUID object
import uuid
doc_uuid = uuid.UUID("550e8400-e29b-41d4-a716-446655440000")
doc = client.get(doc_uuid)

print(doc["body"])
```

**Raises:**
- `YaraNotFoundError` - Document not found or archived
- `YaraConnectionError` - Cannot connect to server

**Note:** Archived documents cannot be retrieved with `get()`. Use `find()` with `include_archived=True`.

---

#### `find(filter_body: dict, include_archived: bool = False) -> list[dict]`

Search for documents matching filter criteria.

**Parameters:**
- `filter_body` (dict): Filter criteria (key-value pairs to match)
- `include_archived` (bool): Include archived documents. Default: `False`

**Returns:** `list[dict]` - List of matching documents

**Example:**
```python
# Find all level 5 users
users = client.find({"level": 5})

# Find users with specific email
users = client.find({"email": "alice@example.com"})

# Find with multiple criteria
products = client.find({
    "category": "electronics",
    "in_stock": True
})

# Include archived documents
all_users = client.find({"username": "bob"}, include_archived=True)

# Find all documents (empty filter)
all_docs = client.find({})
```

**Filter Behavior:**
- All specified key-value pairs must match (AND logic)
- Exact match only (no partial matching)
- Nested keys are not supported in filters

**Raises:**
- `YaraConnectionError` - Cannot connect to server

---

#### `update(doc_id: Union[str, uuid.UUID], version: int, body: dict) -> dict`

Update a document with optimistic locking.

**Parameters:**
- `doc_id` (str | UUID): Document ID to update
- `version` (int): Current version (must match server version)
- `body` (dict): New document body (replaces entire body)

**Returns:** `dict` - Updated document

**Example:**
```python
# Get current document
doc = client.get(doc_id)

# Update with version check
updated = client.update(
    doc_id=doc["_id"],
    version=doc["version"],  # MUST match!
    body={
        "username": "alice",
        "level": doc["body"]["level"] + 1  # Increment level
    }
)

print(f"Updated to version {updated['version']}")
```

**Optimistic Locking:**
The version parameter ensures no conflicting updates. If another client updates the document between your `get()` and `update()`, the version will mismatch and raise `YaraConflictError`.

**Raises:**
- `YaraConflictError` (409) - Version mismatch (someone else updated)
- `YaraNotFoundError` (404) - Document not found or archived
- `YaraBadRequestError` (400) - Invalid body data
- `YaraConnectionError` - Cannot connect to server

---

#### `archive(doc_id: Union[str, uuid.UUID]) -> dict`

Archive (soft delete) a document.

**Parameters:**
- `doc_id` (str | UUID): Document ID to archive

**Returns:** `dict` - Archived document with `archived_at` timestamp

**Example:**
```python
# Archive a document
archived = client.archive(doc_id)
print(f"Archived at: {archived['archived_at']}")

# Archived documents cannot be retrieved
try:
    doc = client.get(doc_id)
except YaraNotFoundError:
    print("Document is archived")

# But can be found with include_archived=True
archived_docs = client.find({"_id": doc_id}, include_archived=True)
```

**Behavior:**
- Sets `archived_at` timestamp
- Increments version
- Document becomes invisible to `get()` and regular `find()`
- Can be retrieved with `find(include_archived=True)`

**Raises:**
- `YaraNotFoundError` (404) - Document not found or already archived
- `YaraConnectionError` - Cannot connect to server

**Note:** YaraDB uses soft deletes. Archived documents are never truly deleted and can be recovered by examining the WAL or storage file.

---

## Error Handling

### Exception Hierarchy

```python
YaraError (base class)
├── YaraConnectionError    # Cannot connect to server
├── YaraNotFoundError      # 404 - Document not found
├── YaraConflictError      # 409 - Version conflict
└── YaraBadRequestError    # 400 - Invalid request data
```

### Exception Details

#### `YaraError`

Base exception class for all YaraDB errors.

**Attributes:**
- `message` (str): Error description
- `status_code` (int | None): HTTP status code

**Example:**
```python
from yaradb_client import YaraError

try:
    doc = client.get("invalid-id")
except YaraError as e:
    print(f"Error: {e.message}")
    print(f"Status: {e.status_code}")
```

---

#### `YaraConnectionError`

Raised when the client cannot connect to the server.

**Common Causes:**
- Server is not running
- Wrong host URL
- Network issues
- Firewall blocking connection

**Example:**
```python
from yaradb_client import YaraConnectionError

try:
    client = YaraClient("http://localhost:9999")  # Wrong port
    client.ping()
except YaraConnectionError as e:
    print(f"Cannot connect: {e}")
```

---

#### `YaraNotFoundError` (404)

Raised when a document is not found or is archived.

**Common Causes:**
- Invalid document ID
- Document was archived
- Document never existed

**Example:**
```python
from yaradb_client import YaraNotFoundError

try:
    doc = client.get("00000000-0000-0000-0000-000000000000")
except YaraNotFoundError:
    print("Document not found!")
```

---

#### `YaraConflictError` (409)

Raised when an update fails due to version mismatch (Optimistic Concurrency Control).

**Common Causes:**
- Another client updated the document
- Stale version number
- Race condition

**Example:**
```python
from yaradb_client import YaraConflictError

try:
    client.update(doc_id="some-id", version=1, body={"data": "new"})
except YaraConflictError:
    print("Version conflict! Someone else updated this document.")
    # Retry with fresh version
    doc = client.get("some-id")
    client.update(doc_id="some-id", version=doc["version"], body={"data": "new"})
```

---

#### `YaraBadRequestError` (400)

Raised when the request data is invalid.

**Common Causes:**
- Invalid body structure
- Missing required fields
- Invalid data types

**Example:**
```python
from yaradb_client import YaraBadRequestError

try:
    # Invalid: body must be a dict
    client.create(name="user", body="invalid")
except YaraBadRequestError as e:
    print(f"Bad request: {e.message}")
```

---

### Complete Error Handling Pattern

```python
from yaradb_client import (
    YaraClient,
    YaraConnectionError,
    YaraNotFoundError,
    YaraConflictError,
    YaraBadRequestError,
    YaraError
)

client = YaraClient("http://localhost:8000")

try:
    # Try to update a document
    doc = client.get(doc_id)
    updated = client.update(
        doc_id=doc_id,
        version=doc["version"],
        body={"new": "data"}
    )
    
except YaraNotFoundError:
    print("Document not found or archived")
    
except YaraConflictError:
    print("Version conflict - retrying with fresh version")
    doc = client.get(doc_id)
    updated = client.update(
        doc_id=doc_id,
        version=doc["version"],
        body={"new": "data"}
    )
    
except YaraBadRequestError as e:
    print(f"Invalid request: {e.message}")
    
except YaraConnectionError:
    print("Cannot connect to server - is it running?")
    
except YaraError as e:
    print(f"Unexpected error: {e.message} (status: {e.status_code})")
```

---

## Advanced Usage

### Optimistic Concurrency Control (OCC)

YaraDB uses version-based optimistic locking to prevent conflicting updates.

#### Basic OCC Pattern

```python
def safe_update(client, doc_id, update_fn):
    """
    Safely update a document with retry logic.
    
    Args:
        client: YaraClient instance
        doc_id: Document ID
        update_fn: Function that takes body dict and returns new body
    """
    max_retries = 5
    
    for attempt in range(max_retries):
        try:
            # Get current state
            doc = client.get(doc_id)
            
            # Apply update function
            new_body = update_fn(doc["body"])
            
            # Try to save
            return client.update(
                doc_id=doc_id,
                version=doc["version"],
                body=new_body
            )
            
        except YaraConflictError:
            if attempt == max_retries - 1:
                raise
            continue  # Retry

# Usage
def increment_counter(body):
    body["counter"] = body.get("counter", 0) + 1
    return body

updated = safe_update(client, doc_id, increment_counter)
```

#### Counter Increment Example

```python
def increment_view_count(client, post_id):
    """Safely increment view counter with automatic retry"""
    max_retries = 10
    
    for attempt in range(max_retries):
        post = client.get(post_id)
        
        new_body = post["body"].copy()
        new_body["views"] = new_body.get("views", 0) + 1
        
        try:
            return client.update(
                doc_id=post_id,
                version=post["version"],
                body=new_body
            )
        except YaraConflictError:
            if attempt == max_retries - 1:
                raise ValueError("Too many conflicts - system overloaded")
            time.sleep(0.01 * (attempt + 1))  # Exponential backoff

# Usage
increment_view_count(client, post_id)
```

---

### Batch Operations

#### Batch Create

```python
def batch_create(client, documents):
    """Create multiple documents"""
    results = []
    errors = []
    
    for doc_data in documents:
        try:
            doc = client.create(
                name=doc_data["name"],
                body=doc_data["body"]
            )
            results.append(doc)
        except YaraError as e:
            errors.append({"data": doc_data, "error": str(e)})
    
    return results, errors

# Usage
users = [
    {"name": "user", "body": {"username": "alice"}},
    {"name": "user", "body": {"username": "bob"}},
    {"name": "user", "body": {"username": "charlie"}}
]

created, failed = batch_create(client, users)
print(f"Created: {len(created)}, Failed: {len(failed)}")
```

#### Batch Update

```python
def batch_update(client, updates):
    """
    Update multiple documents.
    
    Args:
        updates: List of (doc_id, update_fn) tuples
    """
    results = []
    
    for doc_id, update_fn in updates:
        try:
            doc = client.get(doc_id)
            new_body = update_fn(doc["body"])
            
            updated = client.update(
                doc_id=doc_id,
                version=doc["version"],
                body=new_body
            )
            results.append(updated)
            
        except YaraError as e:
            print(f"Failed to update {doc_id}: {e}")
    
    return results

# Usage
def level_up(body):
    body["level"] = body.get("level", 1) + 1
    return body

updates = [(user_id_1, level_up), (user_id_2, level_up)]
batch_update(client, updates)
```

---

### Working with Complex Data

#### Nested Objects

```python
# Create document with nested data
user = client.create(
    name="user",
    body={
        "username": "alice",
        "profile": {
            "bio": "Software engineer",
            "avatar": "https://example.com/avatar.jpg",
            "social": {
                "twitter": "@alice",
                "github": "alice"
            }
        },
        "settings": {
            "theme": "dark",
            "notifications": True
        }
    }
)

# Update nested field
doc = client.get(user["_id"])
body = doc["body"]
body["profile"]["bio"] = "Senior Software Engineer"

client.update(
    doc_id=user["_id"],
    version=doc["version"],
    body=body
)
```

#### Arrays and Lists

```python
# Document with arrays
post = client.create(
    name="blog_post",
    body={
        "title": "My Post",
        "tags": ["python", "database", "tutorial"],
        "comments": [
            {"author": "bob", "text": "Great post!"},
            {"author": "charlie", "text": "Very helpful"}
        ]
    }
)

# Add a new tag
doc = client.get(post["_id"])
body = doc["body"]
body["tags"].append("advanced")

client.update(
    doc_id=post["_id"],
    version=doc["version"],
    body=body
)
```

---

### Connection Pooling and Performance

The client uses `requests.Session()` internally for connection pooling:

```python
# Session is reused for all requests
client = YaraClient("http://localhost:8000")

# Efficient: Connection is reused
for i in range(1000):
    client.create(name="doc", body={"index": i})
```

#### Custom Timeouts

```python
# Modify session timeout
client = YaraClient("http://localhost:8000")
client.session.timeout = (5, 10)  # (connect, read) in seconds
```

---

### Context Manager Pattern

```python
class YaraSession:
    """Context manager for YaraDB operations"""
    
    def __init__(self, host):
        self.client = YaraClient(host)
    
    def __enter__(self):
        if not self.client.ping():
            raise RuntimeError("Server is offline")
        return self.client
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        # Cleanup if needed
        pass

# Usage
with YaraSession("http://localhost:8000") as client:
    doc = client.create(name="user", body={"username": "alice"})
    print(f"Created: {doc['_id']}")
```

---

## Best Practices

### 1. Always Check Server Availability

```python
client = YaraClient("http://localhost:8000")

if not client.ping():
    raise RuntimeError("YaraDB server is not available!")

# Proceed with operations
```

### 2. Handle Version Conflicts Gracefully

```python
# ❌ Bad: No retry logic
doc = client.get(doc_id)
client.update(doc_id, doc["version"], new_body)  # May fail

# ✅ Good: Retry on conflict
max_retries = 5
for attempt in range(max_retries):
    try:
        doc = client.get(doc_id)
        client.update(doc_id, doc["version"], new_body)
        break
    except YaraConflictError:
        if attempt == max_retries - 1:
            raise
        continue
```

### 3. Use Specific Exception Handling

```python
# ❌ Bad: Catch all exceptions
try:
    doc = client.get(doc_id)
except Exception:
    pass  # What went wrong?

# ✅ Good: Handle specific cases
try:
    doc = client.get(doc_id)
except YaraNotFoundError:
    # Create new document
    doc = client.create(name="user", body=default_data)
except YaraConnectionError:
    # Retry with exponential backoff
    retry_with_backoff()
```

### 4. Validate Data Before Creating

```python
def create_user(client, username, email):
    # Validate input
    if not username or not email:
        raise ValueError("Username and email are required")
    
    if "@" not in email:
        raise ValueError("Invalid email format")
    
    # Create document
    return client.create(
        name="user",
        body={"username": username, "email": email}
    )
```

### 5. Use Meaningful Document Names

```python
# ❌ Bad: Generic names
client.create(name="data", body={...})
client.create(name="item", body={...})

# ✅ Good: Descriptive names
client.create(name="user_account", body={...})
client.create(name="blog_post", body={...})
client.create(name="order", body={...})
```

### 6. Don't Store Sensitive Data in Plain Text

```python
import hashlib

# ❌ Bad: Plain text password
client.create(name="user", body={
    "username": "alice",
    "password": "secret123"  # Never do this!
})

# ✅ Good: Hashed password
password_hash = hashlib.sha256("secret123".encode()).hexdigest()
client.create(name="user", body={
    "username": "alice",
    "password_hash": password_hash
})
```

### 7. Use Find Efficiently

```python
# ❌ Bad: Get all then filter in Python
all_docs = client.find({})
users = [d for d in all_docs if d["body"].get("type") == "user"]

# ✅ Good: Filter on server side
users = client.find({"type": "user"})
```

### 8. Clean Up Resources

```python
# Archive old documents periodically
from datetime import datetime, timedelta

def cleanup_old_documents(client, days=30):
    """Archive documents older than N days"""
    cutoff = datetime.now() - timedelta(days=days)
    
    all_docs = client.find({})
    for doc in all_docs:
        created_at = datetime.fromisoformat(doc["created_at"])
        if created_at < cutoff:
            try:
                client.archive(doc["_id"])
            except YaraError as e:
                print(f"Failed to archive {doc['_id']}: {e}")
```

---

## Examples

### Example 1: User Management System

```python
from yaradb_client import YaraClient, YaraNotFoundError
import hashlib

class UserManager:
    def __init__(self, host="http://localhost:8000"):
        self.client = YaraClient(host)
    
    def create_user(self, username, email, password):
        """Create a new user"""
        password_hash = hashlib.sha256(password.encode()).hexdigest()
        
        # Check if username exists
        existing = self.client.find({"username": username})
        if existing:
            raise ValueError(f"Username '{username}' already exists")
        
        return self.client.create(
            name="user",
            body={
                "username": username,
                "email": email,
                "password_hash": password_hash,
                "created_at": datetime.now().isoformat(),
                "is_active": True,
                "login_count": 0
            }
        )
    
    def get_user_by_username(self, username):
        """Find user by username"""
        users = self.client.find({"username": username})
        return users[0] if users else None
    
    def increment_login_count(self, user_id):
        """Safely increment login counter"""
        max_retries = 5
        
        for attempt in range(max_retries):
            try:
                user = self.client.get(user_id)
                body = user["body"]
                body["login_count"] = body.get("login_count", 0) + 1
                
                return self.client.update(
                    doc_id=user_id,
                    version=user["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def deactivate_user(self, user_id):
        """Deactivate user account"""
        user = self.client.get(user_id)
        body = user["body"]
        body["is_active"] = False
        
        return self.client.update(
            doc_id=user_id,
            version=user["version"],
            body=body
        )

# Usage
manager = UserManager()

# Create user
user = manager.create_user("alice", "alice@example.com", "secret123")
print(f"Created user: {user['_id']}")

# Increment login count
manager.increment_login_count(user["_id"])

# Find user
user = manager.get_user_by_username("alice")
print(f"Login count: {user['body']['login_count']}")
```

---

### Example 2: Blog System

```python
from yaradb_client import YaraClient
from datetime import datetime
from typing import List, Dict

class BlogManager:
    def __init__(self, host="http://localhost:8000"):
        self.client = YaraClient(host)
    
    def create_post(self, title: str, content: str, author: str, tags: List[str] = None) -> Dict:
        """Create a new blog post"""
        return self.client.create(
            name="blog_post",
            body={
                "title": title,
                "content": content,
                "author": author,
                "tags": tags or [],
                "views": 0,
                "likes": 0,
                "comments": [],
                "published_at": datetime.now().isoformat()
            }
        )
    
    def add_comment(self, post_id: str, author: str, text: str) -> Dict:
        """Add a comment to a blog post"""
        max_retries = 5
        
        for attempt in range(max_retries):
            try:
                post = self.client.get(post_id)
                body = post["body"]
                
                comment = {
                    "author": author,
                    "text": text,
                    "timestamp": datetime.now().isoformat()
                }
                body["comments"].append(comment)
                
                return self.client.update(
                    doc_id=post_id,
                    version=post["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def increment_views(self, post_id: str) -> Dict:
        """Increment post view count"""
        max_retries = 10
        
        for attempt in range(max_retries):
            try:
                post = self.client.get(post_id)
                body = post["body"]
                body["views"] = body.get("views", 0) + 1
                
                return self.client.update(
                    doc_id=post_id,
                    version=post["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def get_posts_by_author(self, author: str) -> List[Dict]:
        """Get all posts by an author"""
        return self.client.find({"author": author})
    
    def get_posts_by_tag(self, tag: str) -> List[Dict]:
        """Get all posts with a specific tag"""
        all_posts = self.client.find({})
        return [p for p in all_posts if tag in p["body"].get("tags", [])]
    
    def search_posts(self, keyword: str) -> List[Dict]:
        """Search posts by keyword in title or content"""
        all_posts = self.client.find({})
        keyword_lower = keyword.lower()
        
        results = []
        for post in all_posts:
            title = post["body"].get("title", "").lower()
            content = post["body"].get("content", "").lower()
            
            if keyword_lower in title or keyword_lower in content:
                results.append(post)
        
        return results

# Usage
blog = BlogManager()

# Create a post
post = blog.create_post(
    title="Getting Started with YaraDB",
    content="YaraDB is an amazing document database...",
    author="alice",
    tags=["database", "tutorial", "python"]
)

# Add comments
blog.add_comment(post["_id"], "bob", "Great post!")
blog.add_comment(post["_id"], "charlie", "Very helpful, thanks!")

# Increment views
blog.increment_views(post["_id"])

# Search
results = blog.search_posts("database")
print(f"Found {len(results)} posts about database")
```

---

### Example 3: E-commerce Inventory System

```python
from yaradb_client import YaraClient, YaraConflictError
from typing import Dict, List
from decimal import Decimal

class InventoryManager:
    def __init__(self, host="http://localhost:8000"):
        self.client = YaraClient(host)
    
    def add_product(self, name: str, sku: str, price: float, stock: int, category: str) -> Dict:
        """Add a new product to inventory"""
        # Check if SKU already exists
        existing = self.client.find({"sku": sku})
        if existing:
            raise ValueError(f"Product with SKU '{sku}' already exists")
        
        return self.client.create(
            name="product",
            body={
                "name": name,
                "sku": sku,
                "price": price,
                "stock": stock,
                "category": category,
                "reserved": 0,  # Reserved for orders
                "sold": 0,
                "created_at": datetime.now().isoformat()
            }
        )
    
    def reserve_stock(self, product_id: str, quantity: int) -> Dict:
        """Reserve stock for an order (with retry logic)"""
        max_retries = 10
        
        for attempt in range(max_retries):
            try:
                product = self.client.get(product_id)
                body = product["body"]
                
                available = body["stock"] - body["reserved"]
                if available < quantity:
                    raise ValueError(f"Not enough stock. Available: {available}, Requested: {quantity}")
                
                body["reserved"] += quantity
                
                return self.client.update(
                    doc_id=product_id,
                    version=product["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise ValueError("Too many concurrent reservations. Please try again.")
                continue
    
    def complete_sale(self, product_id: str, quantity: int) -> Dict:
        """Complete a sale and update stock"""
        max_retries = 10
        
        for attempt in range(max_retries):
            try:
                product = self.client.get(product_id)
                body = product["body"]
                
                if body["reserved"] < quantity:
                    raise ValueError("Not enough reserved stock")
                
                body["reserved"] -= quantity
                body["stock"] -= quantity
                body["sold"] += quantity
                
                return self.client.update(
                    doc_id=product_id,
                    version=product["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def cancel_reservation(self, product_id: str, quantity: int) -> Dict:
        """Cancel a stock reservation"""
        max_retries = 10
        
        for attempt in range(max_retries):
            try:
                product = self.client.get(product_id)
                body = product["body"]
                
                body["reserved"] -= quantity
                
                return self.client.update(
                    doc_id=product_id,
                    version=product["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def get_low_stock_products(self, threshold: int = 10) -> List[Dict]:
        """Get products with low stock"""
        all_products = self.client.find({})
        return [p for p in all_products if p["body"]["stock"] < threshold]
    
    def get_products_by_category(self, category: str) -> List[Dict]:
        """Get all products in a category"""
        return self.client.find({"category": category})

# Usage
inventory = InventoryManager()

# Add products
laptop = inventory.add_product(
    name="Gaming Laptop",
    sku="LAP-001",
    price=1299.99,
    stock=50,
    category="electronics"
)

# Reserve stock for order
inventory.reserve_stock(laptop["_id"], quantity=2)

# Complete sale
inventory.complete_sale(laptop["_id"], quantity=2)

# Check low stock
low_stock = inventory.get_low_stock_products(threshold=10)
print(f"Low stock products: {len(low_stock)}")
```

---

### Example 4: Task Management System

```python
from yaradb_client import YaraClient
from datetime import datetime, timedelta
from enum import Enum

class TaskStatus(Enum):
    TODO = "todo"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    CANCELLED = "cancelled"

class TaskManager:
    def __init__(self, host="http://localhost:8000"):
        self.client = YaraClient(host)
    
    def create_task(self, title: str, description: str, assignee: str, 
                    due_date: str = None, priority: str = "medium") -> Dict:
        """Create a new task"""
        return self.client.create(
            name="task",
            body={
                "title": title,
                "description": description,
                "assignee": assignee,
                "status": TaskStatus.TODO.value,
                "priority": priority,
                "due_date": due_date,
                "created_at": datetime.now().isoformat(),
                "completed_at": None,
                "time_spent_minutes": 0
            }
        )
    
    def update_status(self, task_id: str, new_status: TaskStatus) -> Dict:
        """Update task status"""
        max_retries = 5
        
        for attempt in range(max_retries):
            try:
                task = self.client.get(task_id)
                body = task["body"]
                
                body["status"] = new_status.value
                
                if new_status == TaskStatus.COMPLETED:
                    body["completed_at"] = datetime.now().isoformat()
                
                return self.client.update(
                    doc_id=task_id,
                    version=task["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def add_time_spent(self, task_id: str, minutes: int) -> Dict:
        """Add time spent on task"""
        max_retries = 5
        
        for attempt in range(max_retries):
            try:
                task = self.client.get(task_id)
                body = task["body"]
                
                body["time_spent_minutes"] = body.get("time_spent_minutes", 0) + minutes
                
                return self.client.update(
                    doc_id=task_id,
                    version=task["version"],
                    body=body
                )
            except YaraConflictError:
                if attempt == max_retries - 1:
                    raise
                continue
    
    def get_tasks_by_assignee(self, assignee: str) -> List[Dict]:
        """Get all tasks assigned to a user"""
        return self.client.find({"assignee": assignee})
    
    def get_overdue_tasks(self) -> List[Dict]:
        """Get all overdue tasks"""
        all_tasks = self.client.find({})
        now = datetime.now()
        
        overdue = []
        for task in all_tasks:
            if task["body"]["status"] == TaskStatus.COMPLETED.value:
                continue
            
            due_date_str = task["body"].get("due_date")
            if due_date_str:
                due_date = datetime.fromisoformat(due_date_str)
                if due_date < now:
                    overdue.append(task)
        
        return overdue
    
    def get_task_statistics(self, assignee: str) -> Dict:
        """Get task statistics for a user"""
        tasks = self.get_tasks_by_assignee(assignee)
        
        stats = {
            "total": len(tasks),
            "todo": 0,
            "in_progress": 0,
            "completed": 0,
            "cancelled": 0,
            "total_time_minutes": 0
        }
        
        for task in tasks:
            status = task["body"]["status"]
            stats[status] += 1
            stats["total_time_minutes"] += task["body"].get("time_spent_minutes", 0)
        
        return stats

# Usage
tasks = TaskManager()

# Create task
task = tasks.create_task(
    title="Implement user authentication",
    description="Add JWT-based authentication",
    assignee="alice",
    due_date=(datetime.now() + timedelta(days=7)).isoformat(),
    priority="high"
)

# Update status
tasks.update_status(task["_id"], TaskStatus.IN_PROGRESS)

# Add time spent
tasks.add_time_spent(task["_id"], minutes=120)

# Get statistics
stats = tasks.get_task_statistics("alice")
print(f"Alice's tasks: {stats}")
```

---

## Troubleshooting

### Common Issues and Solutions

#### 1. Connection Refused

**Problem:**
```python
YaraConnectionError: Failed to connect to http://localhost:8000
```

**Solutions:**
- Check if YaraDB server is running: `curl http://localhost:8000/ping`
- Verify correct host and port
- Check firewall settings
- Ensure Docker container is running: `docker ps`

```bash
# Start server
docker run -d -p 8000:8000 ashfromsky/yaradb:latest

# Check if running
docker ps | grep yaradb
```

---

#### 2. Version Conflicts

**Problem:**
```python
YaraConflictError: Conflict: Document version mismatch. DB is at 5, you sent 3
```

**Solutions:**
- Implement retry logic with fresh version
- Use the safe update pattern from Advanced Usage
- Reduce concurrent access to the same document

```python
# Solution: Retry with fresh version
def safe_update_with_retry(client, doc_id, update_fn):
    max_retries = 5
    for attempt in range(max_retries):
        try:
            doc = client.get(doc_id)
            new_body = update_fn(doc["body"])
            return client.update(doc_id, doc["version"], new_body)
        except YaraConflictError:
            if attempt == max_retries - 1:
                raise
            time.sleep(0.01 * (attempt + 1))  # Exponential backoff
```

---

#### 3. Document Not Found After Creation

**Problem:**
```python
doc = client.create(...)
# ... some operations ...
client.get(doc["_id"])  # YaraNotFoundError
```

**Solutions:**
- Check if document was archived
- Verify you're using the correct ID
- Use `find()` with `include_archived=True` to check

```python
# Check if archived
results = client.find({"_id": doc_id}, include_archived=True)
if results:
    print("Document was archived")
```

---

#### 4. Import Errors

**Problem:**
```python
ModuleNotFoundError: No module named 'yaradb_client'
```

**Solutions:**
```bash
# Reinstall package
pip uninstall yaradb-client
pip install yaradb-client

# Or install from source
pip install git+https://github.com/illusiOxd/yaradb-client-py.git
```

---

#### 5. Timeout Errors

**Problem:**
Operations hang or timeout.

**Solutions:**
```python
# Set custom timeout
client = YaraClient("http://localhost:8000")
client.session.timeout = (5, 30)  # (connect, read) in seconds

# Or for specific request
response = client.session.get(url, timeout=10)
```

---

#### 6. JSON Serialization Errors

**Problem:**
```python
TypeError: Object of type datetime is not JSON serializable
```

**Solutions:**
```python
from datetime import datetime

# ❌ Bad: datetime object
client.create(name="event", body={
    "timestamp": datetime.now()  # Not serializable!
})

# ✅ Good: Convert to ISO string
client.create(name="event", body={
    "timestamp": datetime.now().isoformat()
})
```

---

### Debug Mode

Enable detailed logging:

```python
import logging

# Enable debug logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("yaradb_client")

# Now all requests will be logged
client = YaraClient("http://localhost:8000")
doc = client.create(name="test", body={"data": "test"})
```

---

### Performance Issues

**Problem:** Slow operations

**Solutions:**

1. **Use connection pooling (already enabled by default)**
2. **Batch operations instead of loops**
3. **Reduce retry counts if not needed**
4. **Use find() efficiently**

```python
# ❌ Bad: N+1 queries
for user_id in user_ids:
    user = client.get(user_id)  # Separate request each time

# ✅ Good: Single query
all_users = client.find({})
users = [u for u in all_users if u["_id"] in user_ids]
```

---

### Getting Help

If you're still stuck:

1. **Check the logs**
   ```bash
   docker logs yaradb_server
   ```

2. **Test server directly**
   ```bash
   curl -X POST http://localhost:8000/document/create \
     -H "Content-Type: application/json" \
     -d '{"name":"test","body":{"data":"test"}}'
   ```

3. **Open an issue**
   - [[Client Issues](https://github.com/illusiOxd/yaradb-client-py/issues)](https://github.com/illusiOxd/yaradb-client-py/issues)
   - [[Server Issues](https://github.com/illusiOxd/yaradb/issues)](https://github.com/illusiOxd/yaradb/issues)

4. **Include in your report:**
   - Python version
   - yaradb-client version
   - YaraDB server version
   - Full error traceback
   - Minimal reproducible example

---

## Contributing

We welcome contributions! Here's how you can help:

### Reporting Bugs

1. Check [[existing issues](https://github.com/illusiOxd/yaradb-client-py/issues)](https://github.com/illusiOxd/yaradb-client-py/issues)
2. Create a new issue with:
   - Clear description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details

### Suggesting Features

1. Open a feature request issue
2. Describe the use case
3. Explain why it would be useful

### Submitting Pull Requests

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Make your changes
4. Add tests if applicable
5. Update documentation
6. Commit with clear messages
   ```bash
   git commit -m "Add amazing feature"
   ```
7. Push and create PR
   ```bash
   git push origin feature/amazing-feature
   ```

### Development Setup

```bash
# Clone repo
git clone https://github.com/illusiOxd/yaradb-client-py.git
cd yaradb-client-py

# Install in development mode
pip install -e .

# Install dev dependencies
pip install pytest pytest-cov black flake8

# Run tests
pytest

# Format code
black yaradb_client/

# Lint
flake8 yaradb_client/
```

### Code Style

- Follow PEP 8
- Use type hints
- Write docstrings
- Add tests for new features
- Keep functions focused and small

### Testing

```python
# Run all tests
pytest

# Run with coverage
pytest --cov=yaradb_client

# Run specific test
pytest tests/test_client.py::test_create
```

### Documentation

- Update README.md for user-facing changes
- Add docstrings to new functions
- Update this wiki for major features

---

## License

MIT License - see [[LICENSE](https://github.com/illusiOxd/yaradb-client-py/blob/main/LICENSE)](https://github.com/illusiOxd/yaradb-client-py/blob/main/LICENSE) file

Copyright (c) 2025 Tymofii Shchur Viktorovych

---

## Changelog

### v0.1.1 (2025-11-04)
- Initial release
- Basic CRUD operations
- Optimistic locking support
- Custom exception classes
- Connection pooling

### Roadmap

#### v0.2.0 (Planned)
- Async support (asyncio)
- Batch operations endpoint
- Connection retry logic
- Request timeout configuration

#### v0.3.0 (Planned)
- Transaction support
- Advanced querying
- Pagination
- Sorting and filtering

---

## Resources

### Official Links
- **Client GitHub:** https://github.com/illusiOxd/yaradb-client-py
- **Server GitHub:** https://github.com/illusiOxd/yaradb
- **PyPI Package:** https://pypi.org/project/yaradb-client/
- **Docker Hub:** https://hub.docker.com/r/ashfromsky/yaradb

### Documentation
- [[Server Documentation](https://github.com/illusiOxd/yaradb/wiki)](https://github.com/illusiOxd/yaradb/wiki)
- [[API Reference](https://github.com/illusiOxd/yaradb/wiki/API-Reference)](https://github.com/illusiOxd/yaradb/wiki/API-Reference)

### Community
- [[Report Bugs](https://github.com/illusiOxd/yaradb-client-py/issues)](https://github.com/illusiOxd/yaradb-client-py/issues)
- [[Request Features](https://github.com/illusiOxd/yaradb-client-py/issues/new)](https://github.com/illusiOxd/yaradb-client-py/issues/new)
- [[Discussions](https://github.com/illusiOxd/yaradb-client-py/discussions)](https://github.com/illusiOxd/yaradb-client-py/discussions)

---

**Made with ❤️ by Tymofii Shchur Viktorovych**