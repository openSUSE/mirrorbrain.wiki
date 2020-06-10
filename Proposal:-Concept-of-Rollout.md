Rollout - is a logical grouping of files, so we can say that particular mirror has or hasn't all files from the group instead of specifying each file individually.

New tables can be added:
```
CREATE TABLE "rollout" (
    "id" serial NOT NULL PRIMARY KEY,
    "dt" timestamp with timezone,
    "path" varchar(512) NOT NULL,
    "desc" varchar(512),
    "gone" timestamp with timezone DEFAULT NULL,
);

CREATE TABLE "rollout_filearr" (
    "rollout_id" serial NOT NULL,
    "filearr_id" int UNIQUE NOT NULL
);

CREATE TABLE "server_rollout" (
    "server_id" int NOT NULL,
    "rollout_id" int NOT NULL
);
```

#### The goals and advantages:
- Don't enumerate each file from rollout for each mirror. Instead - in case when all files from rollout are on some mirror - just insert new record to server_rollout table.
- Don't do scan on mirror after successful rsync-ing new logical group of files. Instead - just insert new record to server_rollout table.
- Concept of rollout is fully optional - all old functionality will not be affected unless rollouts are in use.
- The concept can be combined into [new schema](https://github.com/openSUSE/mirrorbrain/wiki/New-SQL-schema) as well.
- It should be low risk to try in production without affecting hot projects.
#### Disadvantages:
- When files are partially deleted from rollout on main server - they must be deleted from database as well, otherwise scanners may be eventually confused and report that rollout is not fully present on mirror.
- It is needed to make sure that changes in mod_mirrorbrain don't affect performance.
- Operational actions are needed to make use of new concept (see https://github.com/openSUSE/mirrorbrain/wiki/_new#operational-changes-required-to-get-benefits-of-new-concept)
#### Changes required:
- Add --rollout option to `mb makehashes` command, so it will mark all new files added during scan as new logical group (i.e. insert into rollout and rollout_filearr) and print out id of created record.
- Teach scanners to check whether mirror has all files from corresponding rollouts and represent that in filearr and
  server_rollout tables correspondingly.
- Use UNION query in mod_mirrorbrain: in addition to current query which selects servers which present in filearr.mirrors, it is needed to union all servers which have rollout with the same file (if any).
- Add new command `mb add_rollout <mirrorId> <rolloutId>`, so it is possible to mark that mirror has particular logical group of files after successful syncing that group of files

#### Operational changes required to get benefits of new concept:
- Make sure command `mb makehashes --rollout /path/to/projectA` is used as part of adding big releases to main server.
- Make sure `mb add_rollout <rolloutId> <mirrorId>` is used after successful sync of new release of projectA to corresponding mirrors.
- Make sure `mb makehahes` is used after deleting content from main server, so in case when some files were physically removed - they are deleted from table rollout_filearr as well.