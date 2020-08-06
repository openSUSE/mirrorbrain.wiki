# Current situation

1. we have two zsync implementions
   mls
   poeml

   a) mls implemention hijacks the sha1pieces and does *not* work with a normal zsync client. but it is what libzypp does.
      it extends the metalink file with a rolling checksum to speed up the pieces checking.
      
   b) poeml implementation is the standard zsync protocol
      it basically has the whole zsync file in the DB. Depending on the input filesize this can be really big depending on the zsync block size


# zsync block size

If we increase the block size that also influences the blocksize that a client can resume later. We want to keep it as small as possible. This conflicts a bit with the patch to increase the block size.

# TODO

## General

Document that zsync support at least for resuming data requires properly prepared data.
We only do that for repodata files in the OBS, biggest benefit will probably be for the update repositories/tumbleweed.
All implementations should support a filter list (allow/deny_zsync).

It should also be possible to use both at the same time, which it currently is not.

## mls implementation

Merging the code with the poeml implementation would be desirable to simplify the code but it might not be feasible and for the way we use the rolling checksum in the metalink files we only increase DB storage usage for no value.
But what we can do is split out rsums from sha1pieces column to a (zsync|rsum)pieces column. so we can remove the piggyback code that splits it out in mod_mirrorbrain.

## poeml implementation

It is also questionable if we want to store arbitrary large zsync hashes in the DB. Should we tell people to provide zsync files for large files in the filesystem?

##