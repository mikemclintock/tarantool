## bugfix/replication

* Fixed a leader confirming synchronous transactions after a replica, which
  had voted for a new leader in a newer term, reconnected to it (gh-13668).

----
The fix narrows the compatibility with 2.x stated in the "Compatibility"
section of the release notes: synchronous replication is compatible only with
2.11 and newer. It is worth mentioning there.
