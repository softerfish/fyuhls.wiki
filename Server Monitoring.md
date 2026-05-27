# Server Monitoring

Server Monitoring tracks host health and storage-node health over time so you can react before uploads fail, nodes fill up, or remote storage starts timing out.

## What to watch first

Start with the main host running fyuhls:

- CPU
- RAM
- disk usage
- general responsiveness

Then review each storage node:

- uptime
- responsiveness
- capacity trend
- warning history

## How to use this page well

1. Check the main web server first.
2. Review each storage node.
3. Act before a node reaches crisis levels.
4. Cross-check the matching node in [Storage Nodes](Storage-Nodes) if you need to change status, capacity, or default behavior.

## What the signals usually mean

### High CPU

Often points to:

- thumbnail generation
- overloaded workers
- busy download traffic
- storage retry loops

### High RAM

Often points to:

- worker pressure
- aggressive caching
- background jobs competing with traffic

### High disk usage

Remember the main host still needs room for:

- logs
- temp files
- queue work
- local uploads
- local caches

### Slow or failing node checks

These often explain:

- upload errors
- migration failures
- delayed cleanup
- timeouts against remote storage

## What to do when a node trends high

- mark it read-only
- add capacity
- migrate files away
- stop using it as the default target

Do this before uploads begin failing, not after.

## If monitoring looks blank or frozen

Check:

- cron health
- whether fyuhls can reach the monitored hosts
- whether node configuration is still current

## Related pages

- [Storage Nodes](Storage-Nodes)
- [Scaling Guide](Scaling-Guide)
- [System Status and Diagnostics](System-Status-and-Diagnostics)
- [Cron and Heartbeat](Cron-and-Heartbeat)
