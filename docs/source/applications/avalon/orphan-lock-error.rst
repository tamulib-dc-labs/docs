Avalon orphan lock · RST
Avalon Worker: Orphaned Redis Lock on BatchScanJob
===================================================
 
Overview
--------
 
Avalon uses the ``activejob-uniqueness`` gem to prevent duplicate background
jobs from being enqueued simultaneously. When a job is enqueued, the gem sets
a lock key in Redis. When the job completes normally, the lock is released.
 
If the worker process is killed before the job finishes (due to an OOM kill,
container crash, or ungraceful shutdown) the lock is never released. This
leaves an **orphaned lock** in Redis that blocks all future attempts to enqueue
that job.
 
Symptoms
--------
 
The following log pattern repeating every ~1 minute in the ``avalonworker``
container indicates an orphaned lock on ``BatchScanJob``::
 
    INFO: Not unique BatchScanJob (Job ID: xxxxxxxx-...) \
      (Lock key: activejob_uniqueness:batch_scan_job:no_arguments)
    INFO: Failed enqueuing BatchScanJob to Sidekiq(default), \
      a before_enqueue callback halted the enqueuing execution.
 
The batch scanning cron job runs every minute. Each attempt is blocked because
the lock key still exists in Redis from the previous (now dead) job.
 
Root Cause
----------
 
In a Kubernetes/containerized environment, the worker pod can be killed by the
operating system when it exceeds its memory limit (**OOMKilled**, exit code
137). A SIGKILL bypass all Ruby cleanup code, so the ``after_perform``
callback that would normally release the lock never runs.
 
You can confirm an OOM kill was the cause by inspecting the pod's last
termination state::
 
    kubectl describe pod <avalonworker-pod-name> -n <namespace>
 
Look for output like::
 
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Tue, 09 Jun 2026 10:43:43 -0500
      Finished:     Wed, 10 Jun 2026 08:36:48 -0500
 
How to Fix
----------
 
**Step 1: Open a Rails console on the worker container**
 
 
For Kubernetes::
 
    kubectl exec -it <avalonworker-pod-name> -n <namespace> -- rails console
 
**Step 2: Delete the orphaned Redis lock key**
 
Paste the following into the Rails console::
 
    Sidekiq.redis { |r| r.del("activejob_uniqueness:batch_scan_job:no_arguments") }
 
A return value of ``1`` confirms the key existed and was deleted. A return
value of ``0`` means the key was not found (the lock may have already expired
or been cleared).
 
**Step 3: Verify recovery**
 
Within one minute, the cron job will attempt to enqueue ``BatchScanJob``
again. Watch the logs for a successful enqueue::
 
    INFO: Enqueued BatchScanJob (Job ID: ...) to Sidekiq(default)
 
If you still see the "Not unique" message, check whether a ``BatchScanJob``
is currently running or stuck in the Sidekiq UI (Busy or Retries tabs).
 
Prevention
----------
 
The root cause of the recurring orphaned lock is the worker pod being OOM
killed. Address this to reduce recurrence:
 
- **Increase the memory limit** on the ``avalonworker`` container in your
  Kubernetes workload configuration to give jobs more headroom.
 
- **Monitor memory usage** over time using Kubernetes metrics or Rancher's
  built-in graphs to understand peak usage during transcoding.
 
- **Offload transcoding** to an external GPU-capable service (e.g., AWS
  MediaConvert, or a pre-transcoding workflow using an NVIDIA DGX) so the
  worker is not processing large media files in memory.
 
- **Add a lock TTL** to ``BatchScanJob`` so orphaned locks auto-expire without
  manual intervention. In the job class, look for the ``unique`` configuration
  and add a ``lock_ttl`` option, for example ``lock_ttl: 10.minutes``.
 
Reference
---------
 
- `activejob-uniqueness gem <https://github.com/veeqo/activejob-uniqueness>`_
- `Sidekiq documentation <https://github.com/sidekiq/sidekiq/wiki>`_
- `Avalon Batch Ingest documentation <https://samvera.atlassian.net/wiki/spaces/AVALON/pages/3214934038/Batch+Ingest>`_
