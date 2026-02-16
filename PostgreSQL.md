postgresql.conf

# Add settings for extensions here
max_connections = 100			# (change requires restart)
shared_buffers = 8GB			# min 128kB (change requires restart)
work_mem = 32MB				# min 64kB
maintenance_work_mem = 1GB		# min 64kB

max_parallel_workers = 8		# number of max_worker_processes that can be used in parallel operations
max_parallel_maintenance_workers = 4	# limited by max_parallel_workers
max_parallel_workers_per_gather = 2	# limited by max_parallel_workers
max_worker_processes = 16		# (change requires restart)

statement_timeout = 480000 # 8min #300000 # 5min				# in milliseconds, 0 is disabled
lock_timeout = 15000  # 15sec				# in milliseconds, 0 is disabled
idle_in_transaction_session_timeout = 300000 # 5min	# in milliseconds, 0 is disabled

random_page_cost = 1.1			# same scale as above
default_statistics_target = 100	# range 1-10000
effective_cache_size = 24GB

autovacuum_vacuum_threshold = 50	# min number of row updates before vacuum
autovacuum_vacuum_scale_factor = 0.05	# fraction of table size before vacuum
autovacuum_analyze_threshold = 50	# min number of row updates before analyze
autovacuum_analyze_scale_factor = 0.05	# fraction of table size before analyze
autovacuum_max_workers = 5		# max number of autovacuum subprocesses (change requires restart)
autovacuum_vacuum_cost_limit = 500	# default vacuum cost limit for autovacuum, -1 means use vacuum_cost_limit

log_connections = on
log_disconnections = on
log_min_duration_statement = 1000	# -1 is disabled, 0 logs all statements
log_lock_waits = on			# log lock waits >= deadlock_timeout

max_wal_size = 4GB
min_wal_size = 1GB
checkpoint_timeout = 5min		# range 30s-1d
#checkpoint_completion_target = 0.9	# checkpoint target duration, 0.0 - 1.0
wal_buffers = 32MB			# min 32kB, -1 sets based on shared_buffers (change requires restart)
max_wal_senders = 5		# max number of walsender processes (change requires restart)
wal_level = replica			# minimal, replica, or logical (change requires restart)

archive_mode = on		# enables archiving; off, on, or always (change requires restart)
archive_command = ''		# command to use to archive a WAL file placeholders: %p = path of file to archive %f = file name only e.g. 'test ! -f /mnt/server/archivedir/%f && cp %p /mnt/server/archivedir/%
