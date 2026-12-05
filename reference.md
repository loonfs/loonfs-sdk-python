# Reference
## Capabilities
<details><summary><code>client.capabilities.<a href="src/loonfs/capabilities/client.py">retrieve</a>() -> CapabilityDocument</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a summary of supported features and limits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.capabilities.retrieve()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## namespaces
<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">list</a>(...) -> ListNamespacesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists the store's namespaces in object-key order (namespace ID order, except that an ID sorts after the longer IDs that extend it with `-` or `.`), and returns for each one the object that `GET /v0/namespaces/{namespace_id}` returns. The list leaves out deleted namespaces unless `include_deleted` is `true`. A deleted namespace has `deleted_at_ms`, and every other request to a deleted namespace returns `namespace_deleted`. The list leaves out namespaces whose creation hasn't finished, so a page can have fewer namespaces than `limit`, even none, and still include `next_cursor`. Without `limit`, a page lists up to 100 namespaces.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum number of namespace IDs the page lists from the store.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**include_deleted:** `typing.Optional[bool]` — Whether the page lists deleted namespaces too. The default is `false`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">create</a>(...) -> NamespaceMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new empty namespace. Without `namespace_id` in the request, LoonFS generates an ID. The response's `namespace_id` is the new namespace's ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `typing.Optional[NamespaceId]` 

The durable ID of the new namespace. Without this field, LoonFS generates an ID. The
response's `namespace_id` is the new namespace's ID.
    
</dd>
</dl>

<dl>
<dd>

**retention_window_ms:** `typing.Optional[int]` 

The namespace's retention window, in milliseconds, which must be at least the grace window
(86400000, which is 24 hours). An advance of the floor under the namespace's window, such
as the reference server's maintenance round sends, uses this window. Without this field, the namespace's window is the server's default
window, if the server has one, which the capability document reports as
`namespace.default_retention_window_ms`. A `retention_window` maintenance job can change
or clear the window later.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">retrieve</a>(...) -> NamespaceMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the current head and retention state for a namespace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.retrieve(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">delete</a>(...) -> DeleteNamespaceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks a namespace as deleted. The namespace ID can never be used again to create or fork a namespace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.delete(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**expected_head_seq:** `typing.Optional[CommitSeq]` — The head sequence that the namespace must still have for the delete to succeed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">fork</a>(...) -> NamespaceMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new namespace from the source namespace's current head or from an unexpired snapshot. Without `new_namespace_id` in the request, LoonFS generates an ID. The response's `namespace_id` is the new namespace's ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.fork(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The source namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**new_namespace_id:** `typing.Optional[NamespaceId]` 

The durable ID of the new namespace that the fork creates. Without this field, LoonFS
generates an ID. The response's `namespace_id` is the new namespace's ID.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — An unexpired snapshot to fork from. Without it, the fork starts from the current head.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">merge</a>(...) -> Commit</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Merges a fork's commits into the namespace as one commit. The merge applies the fork's net change since its previous merge, or since the fork point, through `source_through_seq` or the fork's head. A change that conflicts with the namespace returns `merge_conflict`, and nothing is committed. The commit ID makes retries idempotent. The merge's WAL object counts toward the namespace's fold triggers like any commit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.merge(
    namespace_id="demo",
    commit_id="cmt_7kn71d9dq885x91hejz3gvf9p0",
    source_namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace that the merge commits into.
    
</dd>
</dl>

<dl>
<dd>

**commit_id:** `CommitId` — The caller's idempotency key for the merge.
    
</dd>
</dl>

<dl>
<dd>

**source_namespace_id:** `NamespaceId` 

The fork whose commits the merge applies. It has to be a fork of the namespace that the
request merges into.
    
</dd>
</dl>

<dl>
<dd>

**message:** `typing.Optional[str]` — An annotation from the caller. The message is part of the merge's identity.
    
</dd>
</dl>

<dl>
<dd>

**source_through_seq:** `typing.Optional[CommitSeq]` 

The fork sequence that the merge applies the fork's commits through. Without it, the merge
applies them through the fork's head.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">next_merge_range</a>(...) -> NextMergeRange</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns where the fork's next merge into the namespace starts, without planning the merge: the fork's newest merge into the namespace, the fork sequence that the next merge starts after, the fork point, and the fork's head. When the namespace is a rebase's new fork for the fork, the range continues the new fork's replay commits. When a retention floor would refuse the merge with `below_retention_floor`, the response's `outcome` says which floor instead of failing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.next_merge_range(
    namespace_id="demo",
    source_namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace that the fork merges into.
    
</dd>
</dl>

<dl>
<dd>

**source_namespace_id:** `NamespaceId` 

The fork whose next merge into the namespace the query reads. It has to be a fork of the
namespace, or the fork that a rebase replays into the namespace.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the heads of the namespace and the fork. `eventual` (the
default) reads at the heads that the server confirmed last while those confirmations are
younger than the server's `max_staleness_ms`, and `strong` confirms both heads before the
read.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">fork_for_rebase</a>(...) -> NamespaceMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a rebase's new fork from the namespace's head, for a fork of the namespace whose unmerged commits the replay route then replays into the new fork. Without `new_namespace_id` in the request, LoonFS generates an ID. The response's `namespace_id` is the new fork's ID, and its `fork_basis.rebased_from` identifies the fork. A request whose new fork already exists returns `namespace_exists`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.fork_for_rebase(
    namespace_id="demo",
    source_namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace that the fork was forked from.
    
</dd>
</dl>

<dl>
<dd>

**source_namespace_id:** `NamespaceId` 

The fork whose unmerged commits the new fork's replay commits replay. It has to be a fork
of the namespace that the request identifies in its path.
    
</dd>
</dl>

<dl>
<dd>

**new_namespace_id:** `typing.Optional[NamespaceId]` 

The durable ID of the new fork. Without this field, LoonFS generates an ID. The response's
`namespace_id` is the new fork's ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.namespaces.<a href="src/loonfs/namespaces/client.py">replay</a>(...) -> ReplayForkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replays a fork's unmerged commits into the namespace, a rebase's new fork for the fork, as one replay commit, which applies the changes that don't conflict with the new fork and reports the ones that do. Each request continues after the new fork's previous replay commit. The commit ID makes retries idempotent, and a retry of a committed replay commit returns the new fork with the same conflict report. The report counts toward the replay commit's size, so a report that doesn't fit returns `merge_too_large` with a split hint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.namespaces.replay(
    namespace_id="demo",
    commit_id="cmt_7kn71d9dq885x91hejz3gvf9p0",
    source_namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The rebase's new fork, which the replay commit commits into.
    
</dd>
</dl>

<dl>
<dd>

**commit_id:** `CommitId` — The caller's idempotency key for the replay commit.
    
</dd>
</dl>

<dl>
<dd>

**source_namespace_id:** `NamespaceId` 

The fork whose unmerged commits the replay commit replays. The namespace that the request
identifies in its path has to be a rebase's new fork for this fork.
    
</dd>
</dl>

<dl>
<dd>

**message:** `typing.Optional[str]` — An annotation from the caller. The message is part of the replay commit's identity.
    
</dd>
</dl>

<dl>
<dd>

**source_through_seq:** `typing.Optional[CommitSeq]` 

The fork sequence that the replay commit replays the fork's commits through. Without it,
the replay commit replays them through the fork's head.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Changes
<details><summary><code>client.changes.<a href="src/loonfs/changes/client.py">list</a>(...) -> ListChangesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns committed changes after a sequence. A snapshot limits the feed to its captured sequence.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.changes.list(
    namespace_id="demo",
    after_seq=1000000,
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**after_seq:** `CommitSeq` 

The sequence after which to return committed changes. With `event_index`, the commit at
this sequence that the page resumes.
    
</dd>
</dl>

<dl>
<dd>

**split_commits:** `typing.Optional[bool]` 

Whether a page can end inside a commit that alone exceeds the page's budget. The default is
`false`, which returns every commit whole.
    
</dd>
</dl>

<dl>
<dd>

**event_index:** `typing.Optional[int]` 

The `next_event_index` that the previous page returned, which resumes the commit at
`after_seq` at that event. It requires `split_commits=true`. The default is 0, which starts
after the commit at `after_seq`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — A snapshot to read the feed from. The feed ends at the sequence that the snapshot captured.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Commits
<details><summary><code>client.commits.<a href="src/loonfs/commits/client.py">create</a>(...) -> Commit</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Applies one commit, which is an ordered, non-empty list of path operations that are committed together. The commit ID makes retries idempotent. The server checks the request's preconditions against the state before the commit, after it resolves any commit receipt and before it runs the operations. A failed precondition's position is reported in `details.precondition_index`. A request can contain a single operation. If an operation fails, the whole request fails, and for a request with more than one operation, `details.operation_index` reports the failed operation's position.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS, FilesystemOperation_AppendFile

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.commits.create(
    namespace_id="demo",
    commit_id="cmt_7kn71d9dq885x91hejz3gvf9p0",
    operations=[
        FilesystemOperation_AppendFile(
            inline_content="inline_content",
            path="/docs/report.txt",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**commit_id:** `CommitId` — The caller's idempotency key for the whole request.
    
</dd>
</dl>

<dl>
<dd>

**operations:** `typing.List[FilesystemOperation]` — The operations to commit atomically, in order. The list can't be empty.
    
</dd>
</dl>

<dl>
<dd>

**content_tokens:** `typing.Optional[typing.List[ContentToken]]` — One content token for each uploaded `content_ref` that the request uses.
    
</dd>
</dl>

<dl>
<dd>

**message:** `typing.Optional[str]` — An annotation from the caller. The message is part of the commit's identity.
    
</dd>
</dl>

<dl>
<dd>

**preconditions:** `typing.Optional[typing.List[CommitPrecondition]]` — The conditions that the server checks, in order, before it runs any operation.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Diff
<details><summary><code>client.diff.<a href="src/loonfs/diff/client.py">list</a>(...) -> ListDiffResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a page of the inodes whose visible state at `to_seq` differs from their state at `from_seq`, read from the commits between the two sequences.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.diff.list(
    namespace_id="demo",
    from_seq=1000000,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**from_seq:** `CommitSeq` 

The sequence that the diff starts after. Each entry compares an inode's state at this
sequence with its state at `to_seq`. It can't be below the namespace's retention floor.
    
</dd>
</dl>

<dl>
<dd>

**to_seq:** `typing.Optional[CommitSeq]` 

The sequence that the diff ends at, inclusive. The default is the head that the request
reads. A later page passes the `to_seq` that the first page returned.
    
</dd>
</dl>

<dl>
<dd>

**path:** `typing.Optional[str]` — The absolute path of the directory whose subtree the diff reports. The default is the root.
    
</dd>
</dl>

<dl>
<dd>

**after_seq:** `typing.Optional[CommitSeq]` — The `next_after_seq` that the previous page returned. The default is `from_seq`.
    
</dd>
</dl>

<dl>
<dd>

**split_commits:** `typing.Optional[bool]` 

Whether a page can end inside a commit that alone touches more inodes than one page
examines. The default is `false`, which reads every commit whole.
    
</dd>
</dl>

<dl>
<dd>

**event_index:** `typing.Optional[int]` 

The `next_event_index` that the previous page returned, which resumes the commit at
`after_seq` at that event. It requires `split_commits=true`. The default is 0.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum number of commits that the page reads.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Files
<details><summary><code>client.files.<a href="src/loonfs/files/client.py">content</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the current file bytes, a retained revision, or the revision captured by an unexpired snapshot. A `Range` header asks for one byte range of the file instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.files.content(
    namespace_id="namespace_id",
    path="path",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**path:** `str` — The absolute path of the file to read.
    
</dd>
</dl>

<dl>
<dd>

**revision_no:** `typing.Optional[RevisionNo]` — An earlier revision to read. It can't be combined with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — The snapshot whose captured file revision to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**range:** `typing.Optional[str]` — One byte range of the file to read instead of the whole file, as `bytes=start-end`, where `end` is the offset of the last byte, or as `bytes=start-`. An `end` past the last byte reads to the end of the file. Any other value, including a suffix range or several ranges, returns 400 `invalid_request`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/loonfs/files/client.py">create_download</a>(...) -> CreateDownloadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns ordered, signed object ranges that cover exactly `[start_offset, size_bytes)` of the selected revision. Each range includes its signed headers in `transfer.headers`, and the client sends them unchanged. The client checks each range's length and the complete revision's checksum. To resume a download, a client asks for a new download from its current offset. A deployment that can't presign URLs returns 501 `not_supported`. The proxied `GET /filesystem/content` route is still available, up to the `download.service_proxied.max_content_bytes` limit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.files.create_download(
    namespace_id="demo",
    path="/docs/report.txt",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**path:** `AbsolutePath` — The absolute path of the file to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**revision_no:** `typing.Optional[RevisionNo]` 

The revision to read. Omit it to read the path's current revision. It can't be combined with
`snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` 

A snapshot to read the file from. The download reads the revision that the snapshot
captured. It can't be combined with `revision_no`.
    
</dd>
</dl>

<dl>
<dd>

**start_offset:** `typing.Optional[int]` 

The first byte that the download reads. The download covers the revision's bytes from
`start_offset` up to `size_bytes`, so a client that resumes a download asks for a new download
that starts after the bytes it already has. The offset must be less than the revision's
size. For a revision of zero bytes, it must be 0.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/loonfs/files/client.py">list</a>(...) -> ListPathEntriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists a directory from the current state or an unexpired snapshot.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.files.list(
    namespace_id="demo",
    path="path",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**path:** `str` — The absolute path of the directory to list.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**include_attributes:** `typing.Optional[bool]` 

Whether the response includes each entry's attribute map and attribute revision. The default
is `false`, because a page can have many entries and each map can be up to 64 KiB.
    
</dd>
</dl>

<dl>
<dd>

**recursive:** `typing.Optional[bool]` 

Whether the listing includes the directory's whole subtree, depth first, with each
directory's entry before its descendants. The default is `false`, which lists the
directory's children only.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — The snapshot whose captured directory state to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/loonfs/files/client.py">retrieve</a>(...) -> PathEntry</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns path metadata from the current state or an unexpired snapshot.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.files.retrieve(
    namespace_id="demo",
    path="path",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**path:** `str` — The absolute path to read.
    
</dd>
</dl>

<dl>
<dd>

**include_attributes:** `typing.Optional[bool]` 

Whether the response includes the inode's attribute map and attribute revision. The default
is `false`, as on every route that takes this parameter.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — The snapshot whose captured path state to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/loonfs/files/client.py">list_revisions</a>(...) -> ListFileRevisionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resolves the current path to a file inode and returns that file's revisions. If the file might be renamed, use the inode revisions route, which identifies the file by a stable ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.files.list_revisions(
    namespace_id="demo",
    path="path",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**path:** `str` — The absolute path of the file.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` 

The snapshot whose state to list the file's revisions in. The listing starts at the
revision that the snapshot captured.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.files.<a href="src/loonfs/files/client.py">grep</a>(...) -> GrepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches file content with a regular expression, using the namespace's grep index to narrow the candidates. The server checks each candidate against the full pattern and returns matches ordered by the content value of each file's revision, then by `inode_id`, and then by `byte_offset`. It scans every revision committed after the index watermark, unless `allow_stale` skips them. A first page reads the namespace at its head, and a later page reads at the first page's head. The deployment must serve grep, and the namespace must have a materialized, active grep index.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.files.grep(
    namespace_id="demo",
    pattern="pattern",
    inode_id="ino_000000r0000013kje0d47gc8kw",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**pattern:** `str` 

The search pattern, in the Rust `regex` crate's syntax. Its UTF-8 encoding must be at most
1024 bytes.
    
</dd>
</dl>

<dl>
<dd>

**case_insensitive:** `typing.Optional[bool]` — Whether matching ignores case. The default is `false`.
    
</dd>
</dl>

<dl>
<dd>

**path:** `typing.Optional[str]` 

A complete absolute path that limits matches to its descendants. It can't be combined with
`inode_id`.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `typing.Optional[str]` — An inode that limits matches to its descendants. It can't be combined with `path`.
    
</dd>
</dl>

<dl>
<dd>

**allow_scan:** `typing.Optional[bool]` 

Whether a pattern with no required literal bytes can use a capped exhaustive scan. The
default is `false`.
    
</dd>
</dl>

<dl>
<dd>

**allow_stale:** `typing.Optional[bool]` 

Whether the server returns results from the index alone when the unindexed tail exceeds the
scan budget. The default is `false`.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum number of matches per page.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently a first page confirms the namespace head that it reads. `eventual` (the
default) reads at the head that the server confirmed last while that confirmation is younger
than the server's `max_staleness_ms`, and `strong` confirms the head before the read. A
later page reads at the first page's head.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Trash
<details><summary><code>client.trash.<a href="src/loonfs/trash/client.py">list</a>(...) -> ListTrashResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the namespace's trash entries, oldest deletion first. An entry leaves the trash when it's restored, or when the namespace's retention floor reaches its `deletion_seq`. Each entry includes the inode ID and deletion sequence that a restore needs, and the directory binding that the delete removed.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.trash.list(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## inodes
<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">retrieve</a>(...) -> PathEntry</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the path entry for a visible inode, from the current state or an unexpired snapshot. An unknown or hidden inode returns `inode_not_found`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.retrieve(
    namespace_id="demo",
    inode_id="ino_000000r0000013kje0d47gc8kw",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The inode ID.
    
</dd>
</dl>

<dl>
<dd>

**include_attributes:** `typing.Optional[bool]` 

Whether the response includes the inode's attribute map and attribute revision. The default
is `false`, as on every route that takes this parameter.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — The snapshot whose captured path state to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">list_children</a>(...) -> ListInodeChildrenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists one page of a directory's children, in canonical name key order, from the current state or an unexpired snapshot. The request identifies the directory by its inode ID, so a listing and its later pages stay on the same directory even if the directory is renamed or moved at the same time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.list_children(
    namespace_id="demo",
    inode_id="ino_000000r0000013kje0d47gc8kw",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The directory's inode ID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**include_attributes:** `typing.Optional[bool]` 

Whether the response includes each entry's attribute map and attribute revision. The default
is `false`, because a page can have many entries and each map can be up to 64 KiB.
    
</dd>
</dl>

<dl>
<dd>

**recursive:** `typing.Optional[bool]` 

Whether the listing includes the directory's whole subtree, depth first, with each
directory's entry before its descendants. The default is `false`, which lists the
directory's children only.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — The snapshot whose captured directory state to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">content</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads and verifies the current revision of a visible file inode, wherever the inode is bound, or the revision that an unexpired snapshot captured. A `Range` header asks for one byte range of the file instead. An unknown or hidden inode returns `inode_not_found`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.content(
    namespace_id="namespace_id",
    inode_id="inode_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The file's inode ID.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` — The snapshot whose captured file revision to read.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**range:** `typing.Optional[str]` — One byte range of the file to read instead of the whole file, as `bytes=start-end`, where `end` is the offset of the last byte, or as `bytes=start-`. An `end` past the last byte reads to the end of the file. Any other value, including a suffix range or several ranges, returns 400 `invalid_request`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">create_download</a>(...) -> CreateDownloadByInodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authorizes a direct read of the current revision of a visible file inode, wherever the inode is bound, or of the revision that an unexpired snapshot captured. The presigned URLs read exactly `[start_offset, size_bytes)`, as on the path route. The response doesn't include a path.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.create_download(
    namespace_id="demo",
    inode_id="ino_000000r0000013kje0d47gc8kw",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The file's inode ID.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` 

A snapshot to read the file from. The download reads the revision that the snapshot
captured.
    
</dd>
</dl>

<dl>
<dd>

**start_offset:** `typing.Optional[int]` 

The first byte that the download reads. It defaults to 0 and must be less than the file's size.
For a file of zero bytes, it must be 0.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">list_revisions</a>(...) -> ListFileRevisionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the retained revisions of a file inode. The file doesn't need a current path.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.list_revisions(
    namespace_id="demo",
    inode_id="ino_000000r0000013kje0d47gc8kw",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The file's inode ID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` 

The snapshot whose state to list the file's revisions in. The listing starts at the
revision that the snapshot captured.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head. `eventual` (the default) reads at the
head that the server confirmed last while that confirmation is younger than the server's
`max_staleness_ms`, and `strong` confirms the head before the read. It can't be combined
with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">revision_content</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads and verifies one retained file revision by inode ID and revision number, at the live head or in the state that a snapshot or a fork snapshot keeps. A `Range` header asks for one byte range of the revision instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.revision_content(
    namespace_id="namespace_id",
    inode_id="inode_id",
    revision_no=1000000,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The file's inode ID.
    
</dd>
</dl>

<dl>
<dd>

**revision_no:** `RevisionNo` — The revision number.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` 

A snapshot, or one of the namespace's fork snapshots, whose state to find the revision
in. The snapshot's manifest keeps the revision after the namespace's retention floor passes it.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head that it finds the revision in. `eventual`
(the default) reads at the head that the server confirmed last while that confirmation is
younger than the server's `max_staleness_ms`, and `strong` confirms the head before the
read. It can't be combined with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**range:** `typing.Optional[str]` — One byte range of the file to read instead of the whole file, as `bytes=start-end`, where `end` is the offset of the last byte, or as `bytes=start-`. An `end` past the last byte reads to the end of the file. Any other value, including a suffix range or several ranges, returns 400 `invalid_request`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inodes.<a href="src/loonfs/inodes/client.py">create_revision_download</a>(...) -> CreateDownloadByInodeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authorizes a direct read of one retained inode revision. With `snapshot_id`, the server finds the revision in the snapshot instead of at the live head. The presigned URLs read exactly `[start_offset, size_bytes)`, as on the path route. The response doesn't include a path.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.inodes.create_revision_download(
    namespace_id="demo",
    inode_id="ino_000000r0000013kje0d47gc8kw",
    revision_no=1000000,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**inode_id:** `InodeId` — The file's inode ID.
    
</dd>
</dl>

<dl>
<dd>

**revision_no:** `RevisionNo` — The revision number.
    
</dd>
</dl>

<dl>
<dd>

**consistency:** `typing.Optional[Consistency]` 

How recently the read confirms the namespace head that it finds the revision in. `eventual`
(the default) reads at the head that the server confirmed last while that confirmation is
younger than the server's `max_staleness_ms`, and `strong` confirms the head before the
read. It can't be combined with `snapshot_id`.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `typing.Optional[SnapshotId]` 

A snapshot to find the revision in instead of the live head. The snapshot keeps the
revision readable after the namespace's retention floor passes it, and a revision committed
after the snapshot returns `revision_not_found`.
    
</dd>
</dl>

<dl>
<dd>

**start_offset:** `typing.Optional[int]` 

The first byte that the download reads. It defaults to 0 and must be less than the revision's
size. For a revision of zero bytes, it must be 0.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Snapshots
<details><summary><code>client.snapshots.<a href="src/loonfs/snapshots/client.py">list</a>(...) -> ListSnapshotsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists snapshots in snapshot ID order. The list leaves out expired snapshots, deleted snapshots, and fork snapshots, which the maintenance snapshot inventory lists. A deleted namespace returns `namespace_deleted`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.snapshots.list(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="src/loonfs/snapshots/client.py">create</a>(...) -> Snapshot</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a snapshot of the current namespace state. The server first folds any WAL tail after the current manifest. Every accepted call creates a new snapshot with a new ID, and the name is a label, not a key. A snapshot with `ttl_ms` expires that many milliseconds from the server's current time, and a snapshot without it doesn't expire. The snapshot keeps its manifest until garbage collection deletes it, after it expires or is deleted and its grace window passes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.snapshots.create(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 

The snapshot's label, which doesn't need to be unique. Omit the field for a snapshot with no
label.
    
</dd>
</dl>

<dl>
<dd>

**ttl_ms:** `typing.Optional[int]` 

The snapshot's lifetime in milliseconds, counted from the server's current time. Omit it to
keep the snapshot until it's deleted.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="src/loonfs/snapshots/client.py">retrieve</a>(...) -> Snapshot</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one snapshot, as the snapshot listing returns it. A missing ID, the ID of an expired or deleted snapshot, or the ID of a fork snapshot returns `snapshot_not_found`. A deleted namespace returns `namespace_deleted`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.snapshots.retrieve(
    namespace_id="demo",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `SnapshotId` — The snapshot ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="src/loonfs/snapshots/client.py">delete</a>(...) -> DeleteSnapshotResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a snapshot by recording the server's current time as its delete time. From then on, the snapshot can't be read, forked, extended, or retrieved, and the snapshot listing leaves it out. Garbage collection can then reclaim its unreferenced manifest and runs after the grace window. Deleting a missing or deleted snapshot succeeds without a write, so repeating the request has the same result. The ID of a fork snapshot returns `snapshot_not_found`. Deletion stays available after the namespace is deleted, except to a request with principals, which returns `namespace_deleted`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.snapshots.delete(
    namespace_id="demo",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `SnapshotId` — The snapshot ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.snapshots.<a href="src/loonfs/snapshots/client.py">extend</a>(...) -> Snapshot</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Moves an unexpired snapshot's expiry to `ttl_ms` from the server's current time. The expiry never moves earlier, so a snapshot without an expiry is returned unchanged. A missing, deleted, or expired snapshot returns `snapshot_not_found`. Repeating the request has the same result.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.snapshots.extend(
    namespace_id="demo",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
    ttl_ms=1000000,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `SnapshotId` — The snapshot ID.
    
</dd>
</dl>

<dl>
<dd>

**ttl_ms:** `int` — The new lifetime in milliseconds, counted from the server's current time.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## uploads
<details><summary><code>client.uploads.<a href="src/loonfs/uploads/client.py">create</a>(...) -> UploadSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts an upload session for content that a later commit can reference. A service-proxied upload sends the bytes through the server, and a direct PUT upload returns a presigned URL for the upload.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS, CreateUploadBody_DirectMultipart

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.uploads.create(
    namespace_id="demo",
    request=CreateUploadBody_DirectMultipart(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CreateUploadBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uploads.<a href="src/loonfs/uploads/client.py">retrieve</a>(...) -> UploadSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an upload session. An open `direct_put` session includes a new presigned URL for the upload. A completed session includes a new content token, so the client can retry the commit without uploading the content again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.uploads.retrieve(
    namespace_id="demo",
    upload_id="upl_2dhwp939xk9r7srv8t5cz5yw4c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**upload_id:** `UploadId` — The upload session ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uploads.<a href="src/loonfs/uploads/client.py">abort</a>(...) -> UploadSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Aborts an open upload session and deletes the object that the session was writing. Repeating the request succeeds, but a completed session can't be aborted. An abort still runs after the namespace is deleted, and returns `namespace_deleted` once the namespace is retired.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.uploads.abort(
    namespace_id="demo",
    upload_id="upl_2dhwp939xk9r7srv8t5cz5yw4c",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**upload_id:** `UploadId` — The upload session ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uploads.<a href="src/loonfs/uploads/client.py">complete</a>(...) -> UploadSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Completes an upload. The request mode must match the mode that started the session. A direct upload includes a content claim, and a multipart upload also includes the completed parts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS, CompleteUploadBody_DirectMultipart, UploadContentClaim, Checksum, CompletedUploadPart

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.uploads.complete(
    namespace_id="demo",
    upload_id="upl_2dhwp939xk9r7srv8t5cz5yw4c",
    request=CompleteUploadBody_DirectMultipart(
        content=UploadContentClaim(
            checksum=Checksum(
                algorithm="crc64nvme",
                value="value",
            ),
            size_bytes=1000000,
        ),
        parts=[
            CompletedUploadPart(
                checksum=Checksum(
                    algorithm="crc64nvme",
                    value="value",
                ),
                etag="etag",
                part_number=1,
            )
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**upload_id:** `UploadId` — The upload session ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CompleteUploadBody` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uploads.<a href="src/loonfs/uploads/client.py">put_content</a>(...) -> UploadSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uploads bytes into a service-proxied upload session and returns the open session with the staged content reference.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
client.uploads.put_content(...)
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**upload_id:** `UploadId` — The upload session ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Union[bytes, typing.Iterator[bytes], typing.AsyncIterator[bytes]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.uploads.<a href="src/loonfs/uploads/client.py">sign_parts</a>(...) -> SignUploadPartsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one short-lived presigned URL for each requested part of an open `direct_multipart` session. Each presigned URL is bound to the part's checksum. To retry a part, a client asks for its presigned URL again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS, UploadPartChecksumClaim, Checksum

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.uploads.sign_parts(
    namespace_id="demo",
    upload_id="upl_2dhwp939xk9r7srv8t5cz5yw4c",
    parts=[
        UploadPartChecksumClaim(
            checksum=Checksum(
                algorithm="crc64nvme",
                value="value",
            ),
            part_number=1,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**upload_id:** `UploadId` — The upload session ID.
    
</dd>
</dl>

<dl>
<dd>

**parts:** `typing.List[UploadPartChecksumClaim]` — The parts to authorize. A repeated part number replaces the earlier upload of that part.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance Diagnostics
<details><summary><code>client.maintenance.diagnostics.<a href="src/loonfs/maintenance/diagnostics/client.py">retrieve</a>(...) -> NamespaceDiagnostics</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns namespace state together with the current manifest and visible WAL tail.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.diagnostics.retrieve(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance Due
<details><summary><code>client.maintenance.due.<a href="src/loonfs/maintenance/due/client.py">retrieve</a>(...) -> DueMaintenanceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the maintenance that the namespace's writer has due: a fold of the WAL tail, a metadata compaction unit, an advance of the retention floor under the namespace's retention window, and, on a server whose configuration includes the grep index (whether or not its writer builds), index work. Each item that isn't due yet reports when it becomes due, as a Unix time in milliseconds on the server's clock, as `on_wal_growth` for a fold whose WAL tail has no commit, as `on_commit` for a retention advance on a namespace with no commit above its floor, or as `no_window` for a retention advance on a namespace without a retention window. The report is a read. It reads the namespace's current manifest and WAL tail from the store, and for a namespace with a retention window the first commit above the floor and no other commit, claims nothing, opens no writer session and writes nothing, so it costs the same whether or not the server has a writer session for the namespace (6 requests for an idle namespace whose manifest is cached). On a server whose configuration includes the grep index, the check of index work loads the namespace's newest manifest again (3 more requests), and for an active index it also reads the change feed above the index.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.due.retrieve(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance GrepIndex
<details><summary><code>client.maintenance.grep_index.<a href="src/loonfs/maintenance/grep_index/client.py">retrieve</a>(...) -> GrepIndex</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reports whether the namespace's grep index is `disabled`, `backfilling`, or `active`, with build progress when it's available. A namespace that has never enabled the index is `disabled`. A deployment that doesn't maintain grep indexes returns `not_supported`, and this operation doesn't change the index.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.grep_index.retrieve(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.maintenance.grep_index.<a href="src/loonfs/maintenance/grep_index/client.py">disable</a>(...) -> GrepIndex</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Disables the namespace's grep index by publishing a namespace manifest whose grep entry lists no segments. The server publishes it as the namespace's writer, so it claims the namespace first when it isn't the writer. Index maintenance stops when a step reads the disabled entry, and garbage collection reclaims the segments later. Repeating the request has the same result. If the grep entry is corrupt, the request replaces it with a disabled entry, so the index can be enabled again. If the entry has another version of the grep format, the request returns `index_corrupt` and leaves the entry unchanged. A deployment that doesn't maintain the grep index returns `not_supported`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.grep_index.disable(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.maintenance.grep_index.<a href="src/loonfs/maintenance/grep_index/client.py">enable</a>(...) -> GrepIndex</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Enables the namespace's grep index. The server publishes the change as the namespace's writer, so it claims the namespace first when it isn't the writer, and the reference server's writer in another process is fenced. On a server whose writer sessions build (its `writer_builds` setting), the server keeps the namespace's session, starts the backfill at the next maintenance interval, and continues until the index is active. On a server whose writer sessions don't build, the request only records the entry, the due report shows the index work as due, and a builder (a process that builds outside the writer) does the work and sends its result to the server as an `install` job. The response reports the index state read after the change. A new enable reports `backfilling`, with the sequence whose files the backfill reads, and an index that was already enabled reports its current status. Repeating the request has the same result. A deployment that doesn't maintain the grep index returns `not_supported`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.grep_index.enable(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance Jobs
<details><summary><code>client.maintenance.jobs.<a href="src/loonfs/maintenance/jobs/client.py">create</a>(...) -> RunMaintenanceJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs one maintenance job for the namespace. The body's `kind` selects the job, which is one of `metadata`, `gc`, `retention`, `retention_window`, or `install`. The response includes the same `kind` and the job's result. A deleted namespace accepts only `gc`. The `metadata`, `retention`, `retention_window`, and `install` jobs publish as the namespace's writer, so a server that isn't the namespace's writer claims the namespace first, and a writer in another process is fenced and its next request is retried. A `metadata` job folds the WAL tail and compacts metadata until nothing is due, or until it publishes 16 compaction units. On a server whose `writer_builds` setting is off, the job folds the tail when a fold is due and runs no compaction unit. A compaction unit can take minutes, so the call can too. When the result's `outcome` is `due`, another `metadata` run continues the work. A `gc` job reads the current manifest, lists the snapshots, and then sweeps every object family under the namespace's prefix to the end, including the segments of extensions such as the grep index. The collection of the namespace's pool, which deletes content objects and upload records, is a job of the pool. Each listing starts at the beginning, and the job doesn't keep a position to continue from. A `retention` job advances the retention floor to the folded manifest head, or to the `target` that the body sets, which is a sequence (`seq`), a time (`cutoff`), or the namespace's own retention window (`window`). A `retention_window` job sets the namespace's retention window to `retention_window_ms`, or clears it when the body doesn't include that field. An `install` job installs the build result that a builder wrote to the namespace's store, and `build_id` is the ID that the builder's write returned. A builder makes a result outside the namespace's writer, either a compaction unit's result or an extension's result, and the body doesn't include the result. The job reads the result's object with one GET before the writer session opens. It then sends one HEAD for each output (each output segment, or each segment that an extension's result adds) and, when it installs, one manifest put, and returns `installed` with the number of the manifest that it published (`manifest_no`) and whether a compaction unit is due on it (`compaction_due`), or `refused` with the `reason`, which shows whether the builder plans again from the current manifest or builds again. A body that doesn't decode returns `invalid_request` before any store request. When the namespace's store has no result under `build_id`, the job returns `build_not_found`. A collection deletes a result that is older than the grace window, whether a job installed it or not, so a job that is sent after that returns `build_not_found` too. An object that doesn't decode as the build result of its key, a result planned from another namespace, a compaction unit's result without an input run or with an input run listed twice, a result that lists a run or a segment twice, an extension's result whose `state` has a member that core reads, and an extension other than `grep` on a server that builds the grep index return `invalid_request` after the GET and before any other store request. For an extension's result, the job then reads the extension's current entry through the writer session (2 requests in a session that has a position, or a load of the current manifest in one without), returns `refused` with `inputs_gone` when the result doesn't apply to that entry, and returns `invalid_request` when the extension can't read the entry after the change or that entry moves the index back, before any HEAD. The request's size doesn't depend on the result's. A result's document is at most 1 GiB, twice the limit of a manifest, because a result lists descriptors of one manifest as its inputs and descriptors of the next manifest as its outputs. The server reads the whole document into memory and keeps the decoded result until the job returns. The job waits for a compaction permit before the GET and keeps the permit until it returns, so the server keeps at most as many results in memory at once as its runtime has compaction permits (2 by default). The number of HEADs is the number of the result's outputs, so it follows the size of the unit that the builder built. A manifest within its 512 MiB limit lists at most about 1.5 million segment descriptors, so an install that publishes sends at most about 1.5 million HEADs. The HEADs come before the install's turn finds that a manifest would exceed that limit, and a result within its 1 GiB limit lists at most about 3 million outputs, so one install sends at most about 3 million HEADs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS, RunMaintenanceJobRequest_Gc

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.jobs.create(
    namespace_id="demo",
    request=RunMaintenanceJobRequest_Gc(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `RunMaintenanceJobRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance Snapshots
<details><summary><code>client.maintenance.snapshots.<a href="src/loonfs/maintenance/snapshots/client.py">list</a>(...) -> ListSnapshotRecordsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists every snapshot, user snapshots and fork snapshots, in snapshot ID order. This is the inventory of what keeps manifests from garbage collection. An expired snapshot stays in the list until garbage collection deletes it, after its expiry plus the grace window, and a deleted snapshot stays, with its `deleted_at_ms`, until its delete time plus the grace window. A cursor continues the listing against the current set of snapshots.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.snapshots.list(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The maximum page size.
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` — The opaque cursor that the previous page returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.maintenance.snapshots.<a href="src/loonfs/maintenance/snapshots/client.py">retrieve</a>(...) -> SnapshotRecord</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one existing snapshot of any owner, as the snapshot inventory lists it, including an expired or deleted snapshot that garbage collection hasn't deleted. A missing ID returns `snapshot_not_found`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.snapshots.retrieve(
    namespace_id="demo",
    snapshot_id="snp_0000000000000tfy68ekkbj6bx",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**snapshot_id:** `SnapshotId` — The snapshot ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance WriterSession
<details><summary><code>client.maintenance.writer_session.<a href="src/loonfs/maintenance/writer_session/client.py">close</a>(...) -> CloseWriterSessionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Closes this server's writer session of the namespace, for a planned move of the namespace to another server. The server refuses new work through the session, waits for the commits that the session admitted and for a running fold, cancels the session's metadata compaction, and then folds the commits left in the session's WAL tail, so the next writer doesn't replay them. The close never claims the namespace. It folds only from the position that the session keeps, under the session's writer epoch, so a session whose tail has no commit, or that has no position (it dropped its position after a failed load), closes without a store request, and reports `tail_folded` as `false` when it had no position. A request that already had the session's handle fails with 503 `writer_session_closed`. A request that arrives during the close waits for it and then opens a new session, which claims the namespace back, as does any later request to this server that claims (a write, a maintenance job, a grep index enable or disable, a deletion, a snapshot that folds, or a job of this server's maintenance round when the server sends jobs), so stop every such request to this server before you close the session. The response's `outcome` is `closed`, with the commits that the close waited for and whether it left the tail folded (`tail_folded`), when the server had an open writer session for the namespace and closed it, and `not_open` when it had none (including a namespace that doesn't exist), or when another writer had fenced the session. Closing a fenced session drops it, so this server's next write opens a new session, which claims the namespace. A request that arrives while another's close runs joins it and returns its outcome, and a request sent after it ended returns `not_open`. A request that reaches the server during its shutdown returns 503 `shutting_down` and closes nothing, because the shutdown closes every session. If the connection ends while the close runs, the close goes on to its end.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.writer_session.close(
    namespace_id="demo",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**namespace_id:** `NamespaceId` — The namespace ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance Store
<details><summary><code>client.maintenance.store.<a href="src/loonfs/maintenance/store/client.py">probe</a>(...) -> ProbeStoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Checks that the configured object store supports the create-if-absent, compare-and-swap, visibility, listing, and ranged-read behavior that LoonFS depends on, and reports the result of each check. The probe runs only when a client calls this route, because it writes and deletes objects. It writes them all under a scratch prefix that isn't a durable object family, and its last check deletes them and confirms that the prefix is empty. If the store fails a check, the response is still 200, and it reports that check as `failed`. If the store declares that it doesn't support an optional capability, the response reports that check as `unsupported`, which isn't a failure. The probe doesn't control whether the deployment can serve presigned direct uploads. The endpoint allowlist controls that, because the probe tests only the server's own requests and never a presigned capability issued to a client.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.store.probe(
    request={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ProbeStoreRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Maintenance Pools Jobs
<details><summary><code>client.maintenance.pools.jobs.<a href="src/loonfs/maintenance/pools/jobs/client.py">create</a>(...) -> RunPoolMaintenanceJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Runs one maintenance job for the pool. The body's `kind` selects the job, which is `gc`. The response includes the same `kind` and the job's result. A `gc` job lists the pool's upload sessions and member entries, reads the roots of every member of the pool, and then sweeps the pool's content objects and upload records to the end. Each listing starts at the beginning, and the job doesn't keep a position to continue from.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from loonfs.server import LoonFS, RunPoolMaintenanceJobRequest_Gc

client = LoonFS(
    token="<token>",
    base_url="https://yourhost.com/path/to/api",
)

client.maintenance.pools.jobs.create(
    pool_id="pool_3s0drmj8em84yb4mnetqkz2j0x",
    request=RunPoolMaintenanceJobRequest_Gc(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**pool_id:** `PoolId` — The pool ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `RunPoolMaintenanceJobRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

