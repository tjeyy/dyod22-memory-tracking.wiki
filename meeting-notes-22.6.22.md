- maybe use hyrise server to connect mulitple clients to same DB instance
  -> connect using postgres client

- maybe have one memory resource per operator instance
  -> no concurrency issues
  -> change `get_memory_resource` in memory resource manager

- better: store statistics to enable post-query insights
  -> (timestamp, allocation) tuples in memory resources 
  -> initially: store statistics indefinitely. later: maybe introduce lifetime management for statistics
  -> one more column in meta memory table: timestamp 

- part of project deliverable: overhead analysis
  -> 5% would be considered considerable overhead and non-negligiblie
    -> in this case: provide option to enable/disable tracking (new flag?)
    -> tracking should be possible in both debug and release builds

- change call sites