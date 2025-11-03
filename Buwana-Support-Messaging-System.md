<html><head></head><body>
<h2>Overview</h2>
<p>The <strong>Buwana Support Conversations System</strong> extends the Buwana user management database to allow unified bug reporting, feedback handling, and internal support response flow across all Buwana‑enabled applications. Users from any Buwana‑connected app can initiate a support conversation; and our dev and support team can respond, track status, tag and prioritize conversations, and coordinate resolution.</p>
<p>This system is intentionally named using <strong>generic conversation/message terminology</strong>, rather than support‑specific labels. The structure allows future evolution to support:</p>
<ul>
<li>
<p>Public community forums</p>
</li>
<li>
<p>Open bug‑tracking workflows</p>
</li>
<li>
<p>Feature‑discussion boards</p>
</li>
<li>
<p>Dev and Center Circle teams monitoring public feedback</p>
</li>
</ul>
<p>By avoiding locked‑in terminology like "tickets" and "comments," this schema remains extensible for future development paths.</p>
<hr>
<h2>Primary Use Case</h2>
<p>Initially, this system will power:</p>
<blockquote>
<p>A unified support channel for all Buwana‑authenticated users using our various client apps.</p>
</blockquote>
<p>It will enable:</p>
<ul>
<li>
<p>Users to submit issues</p>
</li>
<li>
<p>Support staff to read, respond, and manage reports</p>
</li>
<li>
<p>Optional developer assignment</p>
</li>
<li>
<p>Threaded conversation history</p>
</li>
<li>
<p>Tagging, prioritization, and workflow status tracking</p>
</li>
<li>
<p>Attachment uploads (screenshots, logs, etc.)</p>
</li>
<li>
<p>Voting usefulness/importance for prioritization</p>
</li>
<li>
<p>Team members </p>
</li>
</ul>
<p>This ensures the Buwana ecosystem has an integrated support and collaboration pipeline independent from any individual app.</p>
<hr>
<h2>Core Tables</h2>
<p>The following <strong>eighth tables</strong> represent the foundational conversation system:</p>
<ol>
<li>
<p><strong>conversations_tb</strong> — container thread for a user‑initiated discussion</p>
</li>
<li>
<p><strong>messages_tb</strong> — individual message entries inside a conversation</p>
</li>
<li>
<p><strong>attachments_tb</strong> — files associated with a conversation or specific message</p>
</li>
<li>
<p><strong>conversation_upvotes_tb</strong> — user votes signaling importance/support</p>
</li>
<li>
<p><strong>conversation_tags_tb</strong> — central label/catalog table for tagging</p>
</li>
<li>
<p><strong>conversation_tag_map_tb</strong> — many‑to‑many table assigning tags to conversations</p>
</li>
<li>
<p><strong>conversation_readers_tb</strong> — track who has accessed conversations</p>
</li>
<li>
<p><strong>message_reads_tb</strong> — track who has read messages</p>
</li>
</ol>

<hr>
<h2>Table Descriptions</h2>
<ol>
<li>
<p><code>conversations_tb</code></p>
</li>
</ol>
<p>Represents a conversation thread created by a Buwana user. Contains summary, workflow status, optional assignment, and timestamps.</p>
<ol start="2">
<li>
<p><code>messages_tb</code></p>
</li>
</ol>
<p>Stores individual user or staff messages belonging to a conversation. Enables threaded interactions.</p>
<ol start="3">
<li>
<p><code>attachments_tb</code></p>
</li>
</ol>
<p>Stores metadata for uploaded files (e.g., screenshots) attached to either the full conversation or individual messages.</p>
<ol start="4">
<li>
<p><code>conversation_upvotes_tb</code></p>
</li>
</ol>
<p>Tracks Buwana users who upvote a conversation, improving prioritization.</p>
<ol start="5">
<li>
<p><code>conversation_tags_tb</code></p>
</li>
</ol>
<p>Defines the set of available tags.</p>
<ol start="6">
<li>
<p><code>conversation_tag_map_tb</code></p>
</li>
</ol>
<p>Assigns tags to conversations (many‑to‑many relation).</p>
<ol start="7">
<li>
<p><code>conversation_readers_tb</code></p>
</li>
</ol>
<p>Tracks the latest time a user has viewed a conversation. Supports determining unread conversations.</p>
<ol start="8">
<li>
<p><code>message_reads_tb</code></p>
</li>
</ol>
<p>Tracks when a user has read a specific message. Enables per‑message read status.</p>
<hr>
<h1>Table Schemas</h1>
<h2>conversations_tb</h2>

Field | Type | Notes
-- | -- | --
id | BIGINT UNSIGNED PK | Unique conversation ID
user_id | BIGINT UNSIGNED FK | Creator (Buwana user)
title | VARCHAR(255) | Summary title
description | TEXT | Summary body
status | ENUM | Workflow state
priority | ENUM | Priority assignment
category | VARCHAR(100) | Optional classification
assigned_to | BIGINT UNSIGNED | Staff/developer handling
created_at | DATETIME | Creation time
updated_at | DATETIME | Last update
resolved_at | DATETIME NULL | When resolved
closed_at | DATETIME NULL | When fully closed


<pre><code class="language-sql">CREATE TABLE message_reads_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    message_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    read_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_reader (message_id, user_id),
    INDEX (message_id),
    INDEX (user_id)
);
</code></pre>
<hr>







<html><head></head><body><h1>Buwana Support Conversations System</h1>
<h2>Overview</h2>
<p>The <strong>Buwana Support Conversations System</strong> extends the Buwana shared database to allow unified bug reporting, feedback handling, and internal support response flow across all Buwana‑enabled applications. Users from any Buwana‑connected app can initiate a support conversation; support agents and developers can respond, track status, tag and prioritize conversations, and coordinate resolution.</p>
<p>This system is intentionally named using <strong>generic conversation/message terminology</strong>, rather than support‑specific labels. The structure allows future evolution to support:</p>
<ul>
<li>
<p>Public community forums</p>
</li>
<li>
<p>Open bug‑tracking workflows</p>
</li>
<li>
<p>Feature‑discussion boards</p>
</li>
<li>
<p>Hybrid public/private conversations</p>
</li>
</ul>
<p>By avoiding locked‑in terminology like "tickets" and "comments," this schema remains extensible for future development paths.</p>
<hr>
<h2>Primary Use Case</h2>
<p>Initially, this system will power:</p>
<blockquote>
<p>A unified support channel for all Buwana‑authenticated users.</p>
</blockquote>
<p>It will enable:</p>
<ul>
<li>
<p>Users to submit issues</p>
</li>
<li>
<p>Support staff to read, respond, and manage reports</p>
</li>
<li>
<p>Optional developer assignment</p>
</li>
<li>
<p>Threaded conversation history</p>
</li>
<li>
<p>Tagging, prioritization, and workflow status tracking</p>
</li>
<li>
<p>Attachment uploads (screenshots, logs, etc.)</p>
</li>
<li>
<p>Voting usefulness/importance for prioritization</p>
</li>
</ul>
<p>This ensures the Buwana ecosystem has an integrated support and collaboration pipeline independent from any individual app.</p>
<hr>
<h2>Core Tables</h2>
<p>The following <strong>six tables</strong> represent the foundational conversation system:</p>
<ol>
<li>
<p><strong>conversations_tb</strong> — container thread for a user‑initiated discussion</p>
</li>
<li>
<p><strong>messages_tb</strong> — individual message entries inside a conversation</p>
</li>
<li>
<p><strong>attachments_tb</strong> — files associated with a conversation or specific message</p>
</li>
<li>
<p><strong>conversation_upvotes_tb</strong> — user votes signaling importance/support</p>
</li>
<li>
<p><strong>conversation_tags_tb</strong> — central label/catalog table for tagging</p>
</li>
<li>
<p><strong>conversation_tag_map_tb</strong> — many‑to‑many table assigning tags to conversations</p>
</li>
</ol>
<p>A future version will add read‑tracking and advanced metadata.</p>
<hr>
<h2>Table Descriptions</h2>
<ol>
<li>
<p><code>conversations_tb</code></p>
</li>
</ol>
<p>Represents a conversation thread created by a Buwana user. Contains summary, workflow status, optional assignment, and timestamps.</p>
<ol start="2">
<li>
<p><code>messages_tb</code></p>
</li>
</ol>
<p>Stores individual user or staff messages belonging to a conversation. Enables threaded interactions.</p>
<ol start="3">
<li>
<p><code>attachments_tb</code></p>
</li>
</ol>
<p>Stores metadata for uploaded files (e.g., screenshots) attached to either the full conversation or individual messages.</p>
<ol start="4">
<li>
<p><code>conversation_upvotes_tb</code></p>
</li>
</ol>
<p>Tracks Buwana users who upvote a conversation, improving prioritization.</p>
<ol start="5">
<li>
<p><code>conversation_tags_tb</code></p>
</li>
</ol>
<p>Defines the set of available tags.</p>
<ol start="6">
<li>
<p><code>conversation_tag_map_tb</code></p>
</li>
</ol>
<p>Assigns tags to conversations (many‑to‑many relation).</p>
<ol start="7">
<li>
<p><code>conversation_readers_tb</code></p>
</li>
</ol>
<p>Tracks the latest time a user has viewed a conversation. Supports determining unread conversations.</p>
<ol start="8">
<li>
<p><code>message_reads_tb</code></p>
</li>
</ol>
<p>Tracks when a user has read a specific message. Enables per‑message read status.</p>
<hr>
<h1>Table Schemas</h1>
<h2>conversations_tb</h2>

Field | Type | Notes
-- | -- | --
id | BIGINT UNSIGNED PK | Unique conversation ID
user_id | BIGINT UNSIGNED FK | Creator (Buwana user)
title | VARCHAR(255) | Summary title
description | TEXT | Summary body
status | ENUM | Workflow state
priority | ENUM | Priority assignment
category | VARCHAR(100) | Optional classification
assigned_to | BIGINT UNSIGNED | Staff/developer handling
created_at | DATETIME | Creation time
updated_at | DATETIME | Last update
resolved_at | DATETIME NULL | When resolved
closed_at | DATETIME NULL | When fully closed


<pre><code class="language-sql">CREATE TABLE message_reads_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    message_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    read_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_reader (message_id, user_id),
    INDEX (message_id),
    INDEX (user_id)
);
</code></pre>
<hr>



---

## messages_tb
| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Message ID |
| conversation_id | BIGINT UNSIGNED FK | Parent conversation |
| user_id | BIGINT UNSIGNED FK | Author |
| body | TEXT | Message text |
| parent_id | BIGINT UNSIGNED | Optional threaded reply |
| created_at | DATETIME | Creation time |
| updated_at | DATETIME | Last update |

```sql
CREATE TABLE messages_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    conversation_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    body TEXT NOT NULL,
    parent_id BIGINT UNSIGNED NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX (conversation_id),
    INDEX (user_id),
    INDEX (parent_id)
);
```

---

## attachments_tb
| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Attachment ID |
| conversation_id | BIGINT UNSIGNED FK | Linked conversation |
| message_id | BIGINT UNSIGNED FK | Optional linked message |
| file_url | TEXT | Stored file path/URL |
| file_type | VARCHAR(50) | MIME/format |
| created_at | DATETIME | Creation time |

```sql
CREATE TABLE attachments_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    conversation_id BIGINT UNSIGNED NOT NULL,
    message_id BIGINT UNSIGNED NULL,
    file_url TEXT NOT NULL,
    file_type VARCHAR(50),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX (conversation_id),
    INDEX (message_id)
);
```

---

## conversation_upvotes_tb
| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Upvote ID |
| conversation_id | BIGINT UNSIGNED FK | Linked conversation |
| user_id | BIGINT UNSIGNED FK | User who upvoted |
| created_at | DATETIME | Timestamp |

```sql
CREATE TABLE conversation_upvotes_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    conversation_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_vote (conversation_id, user_id),
    INDEX (conversation_id),
    INDEX (user_id)
);
```

---

## conversation_tags_tb
| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Tag ID |
| name | VARCHAR(100) UNIQUE | Display name |
| slug | VARCHAR(100) UNIQUE | URL‑safe identifier |
| description | VARCHAR(255) | Tag purpose |
| created_at | DATETIME | |
| updated_at | DATETIME | |

```sql
CREATE TABLE conversation_tags_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    slug VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(255),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## conversation_tag_map_tb
| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Mapping ID |
| conversation_id | BIGINT UNSIGNED FK | Linked conversation |
| tag_id | BIGINT UNSIGNED FK | Linked tag |
| created_at | DATETIME | |

```sql
CREATE TABLE conversation_tag_map_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    conversation_id BIGINT UNSIGNED NOT NULL,
    tag_id BIGINT UNSIGNED NOT NULL,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_conversation_tag (conversation_id, tag_id),
    INDEX (conversation_id),
    INDEX (tag_id)
);
```

---

## attachments_tb
| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Attachment ID |
| conversation_id | BIGINT UNSIGNED FK | Linked conversation |
| message_id | BIGINT UNSIGNED FK | Linked message (optional) |
| file_url | TEXT | Stored file path/URL |
| file_type | VARCHAR(50) | MIME/format |
| created_at | DATETIME | Timestamp |

```sql
CREATE TABLE attachments_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    conversation_id BIGINT UNSIGNED NOT NULL,
    message_id BIGINT UNSIGNED NULL,
    file_url TEXT NOT NULL,
    file_type VARCHAR(50),
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    INDEX (conversation_id),
    INDEX (message_id)
);
```

---

## conversation_readers_tb
Tracks the latest time a user has viewed a conversation.

| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Row ID |
| conversation_id | BIGINT UNSIGNED FK | Conversation viewed |
| user_id | BIGINT UNSIGNED FK | Viewer |
| last_read_at | DATETIME | Last view time |

```sql
CREATE TABLE conversation_readers_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    conversation_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    last_read_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_reader (conversation_id, user_id),
    INDEX (conversation_id),
    INDEX (user_id)
);
```

---

## message_reads_tb
Tracks when a user has read a specific message.

| Field | Type | Notes |
|-------|------|-------|
| id | BIGINT UNSIGNED PK | Row ID |
| message_id | BIGINT UNSIGNED FK | Message viewed |
| user_id | BIGINT UNSIGNED FK | Viewer |
| read_at | DATETIME | Timestamp |

```sql
CREATE TABLE message_reads_tb (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    message_id BIGINT UNSIGNED NOT NULL,
    user_id BIGINT UNSIGNED NOT NULL,
    read_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_reader (message_id, user_id),
    INDEX (message_id),
    INDEX (user_id)
);
```