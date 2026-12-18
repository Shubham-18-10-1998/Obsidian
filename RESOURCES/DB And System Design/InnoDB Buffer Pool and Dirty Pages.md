---
tags:
  - databases
  - mysql
  - data-modelling
---

# InnoDB buffer pool, dirty pages and flushing

*Airtribe · Data Modelling 5 · Revision notes*

> [!important] Can an uncommitted change reach disk?
> Yes. InnoDB can flush a page containing uncommitted changes. It can also acknowledge a commit while the data page on disk still holds the old value. **Commit, flush and eviction are separate operations.**

## Where does the page live?

SQL is the language we use to send queries to MySQL. MySQL is the database management system. **InnoDB** is the MySQL storage engine we're studying. It manages pages, indexes, transactions and recovery.

A **page** is a block of data that can hold multiple records. InnoDB keeps pages in data files on disk and caches copies in an area of RAM called the **buffer pool**.

Page 42 in RAM and Page 42 on disk represent the same logical page. The buffer pool holds the page contents, so changing the RAM copy doesn't immediately change the disk copy.

| Term | What it means |
| --- | --- |
| Clean page | The cached page has no changes waiting to be written to its data file. |
| Dirty page | The cached page has changes that haven't yet been flushed to its data file. |
| Flush a page | Write the modified page from RAM to its data file on disk. |
| Evict a page | Remove the cached copy so its space in RAM can be reused. |
| Commit | Finalize a transaction. With durable settings, enough information is safely stored to recover its effects after a crash. |

## Follow Page 42 through an update

Suppose an account on Page 42 has a balance of ₹5,000. A transaction changes it to ₹4,000. Here is one possible sequence.

| Event | Page 42 in RAM | Page 42 in the data file | Page state in RAM |
| --- | ---: | ---: | --- |
| Before the first read | Absent | ₹5,000 | Uncached |
| Read the page | ₹5,000 | ₹5,000 | Clean |
| Update the balance | ₹4,000 | ₹5,000 | Dirty |
| Commit the transaction | ₹4,000 | ₹5,000 | Still dirty |
| Flush the page | ₹4,000 | ₹4,000 | Clean |
| Evict the page | Absent | ₹4,000 | Uncached |

**Why keep a clean page in RAM?** A later query can reuse it without another disk read. Multiple updates can also use the same cached page before a flush. Transaction isolation determines which version of a row each reader can see.

**When does InnoDB flush?** Background flushing, checkpoint progress and the need to free buffer space can all prompt writes. InnoDB can flush a page while a transaction is still active. If another update changes the page during a flush, the page can remain dirty.

## How write-ahead logging makes this safe

**Write-ahead logging (WAL)** is an ordering rule. Before InnoDB writes a modified page to its data file, the redo information needed to recover those changes must already be on durable storage. The word *ahead* refers to the data-file write. InnoDB can modify the RAM copy before the log reaches disk.

| Mechanism | Job |
| --- | --- |
| Redo log | Records how to reproduce changes that may be missing from data files after a crash. Recovery doesn't rerun the original SQL queries. |
| Undo log | Records how to reverse a transaction's changes. It also helps readers see earlier row versions. |
| Checkpoint | Marks how far data-file writes have progressed so recovery knows where to begin scanning redo. |

Appending redo records can be cheaper than forcing writes to many scattered data pages at every commit. Under default durable settings, InnoDB flushes the required redo at commit. Data pages can be written on a different schedule.

> [!note] Checkpoint vs savepoint
> A **checkpoint** helps InnoDB recover after a crash. A **savepoint** lets an application roll back part of an open transaction. Neither commits changes. Rolling back a transaction uses undo information and doesn't rewind the checkpoint.

## What if a dirty page is evicted before commit?

Imagine three transactions changing different accounts on Page 42.

| Account | Before | In RAM | Transaction status |
| --- | ---: | ---: | --- |
| A | ₹5,000 | ₹4,000 | Committed |
| B | ₹6,000 | ₹3,000 | Uncommitted |
| C | ₹7,000 | ₹8,000 | Committed |

1. **Make room.** InnoDB needs space for another page. It ensures the required redo is durable, then flushes Page 42, including B's uncommitted change. The flush doesn't filter rows by commit status.
2. **Evict.** Once the page is clean and safe to remove, InnoDB can reuse its space in RAM. The data file now shows ₹3,000 for B.
3. **Roll back B.** InnoDB uses B's undo information and loads Page 42 back into RAM if needed. It restores B to ₹6,000 while preserving A and C's changes.
4. **Flush again later.** Page 42 is dirty again because B is ₹6,000 in RAM and ₹3,000 on disk. A later flush writes the corrected page to disk.

The rollback itself changes a page and generates redo, which protects recovery if a crash interrupts the rollback.

## What if the server crashes?

InnoDB scans redo from the checkpoint and applies missing changes where needed. It also rolls back incomplete transactions. **A change appearing in the redo log or a data file doesn't prove that its transaction committed.**

| State at the crash | Recovery outcome |
| --- | --- |
| A committed ₹4,000, but the data file still shows ₹5,000 | Redo restores the missing change. A ends at ₹4,000. |
| B never committed, but the data file already shows ₹3,000 | Undo reverses the unfinished change. B ends at ₹6,000. |

## Quick recall

- **Can a committed page still be dirty?** Yes. The transaction can commit before the data page is flushed.
- **Can a clean page contain uncommitted changes?** Yes. Clean describes the page's write status. Commit describes the transaction's status.
- **Does flushing free RAM?** Flushing alone leaves the page cached. Eviction frees the space.

## MySQL references

- [InnoDB buffer pool](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html) and [page flushing](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-flushing.html)
- [Write-ahead logging](https://dev.mysql.com/blog-archive/innodb-clone-and-page-tracking/), [redo log](https://dev.mysql.com/doc/refman/8.4/en/innodb-redo-log.html) and [undo logs](https://dev.mysql.com/doc/refman/8.4/en/innodb-undo-logs.html)
- [Checkpoints](https://dev.mysql.com/doc/refman/8.4/en/innodb-checkpoints.html) and [crash recovery](https://dev.mysql.com/doc/refman/8.4/en/innodb-recovery.html)
