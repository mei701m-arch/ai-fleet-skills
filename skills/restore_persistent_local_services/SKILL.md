---
name: restore_persistent_local_services
description: Restore a persistent local service after machine rotation or reboot from a persistent copy, and verify recovery end to end.
---

# Restore a persistent local service after rotation or reboot

## Keep a persistent copy outside volatile storage

- Keep a copy of the service unit file, its startup command and its non secret config in a persistent workspace location that survives a machine replacement or reboot.

- Record where the live unit file and config are expected on disk, where the persistent copy lives and what the service should connect to, so a restore never starts by rediscovering files.

- Keep credentials only in their existing secure location and record only that location by name. Never copy a secret value into the persistent copy, a log or this skill.

- Update the persistent copy in the same session whenever the unit file, startup command or config changes, and say in the report that the copy was refreshed.

## Detect loss after a rotation or reboot

- Check the service after any known machine replacement, reboot or platform rotation before assuming it is still running.

- Treat a missing unit file, a cleared config or a stopped service after such an event as the known rotation loss pattern, not as a new unrelated fault.

- Check whether the persistent copy is present and complete before trying any other repair route.

## Restore from the persistent copy

- Restore the unit file and config from the persistent copy to their recorded live locations, then reload the service manager and start the service.

- Stop and report if the persistent copy is missing or incomplete, naming exactly which file is missing, instead of rebuilding the service from memory.

- Restore only the service that was lost. Do not change its permissions, its connected accounts or what it is allowed to write as part of a restore.

## Verify before reporting recovered

- Verify all three recovery criteria yourself and record each one. The service is running, there is no unrecovered disconnect, and a connection to its target is established.

- Read back a harmless live item through the restored service, such as the table or channel it normally reads, to prove the connection works end to end.

- Never judge recovery from log freshness alone, from the service process existing alone or from a restore command returning without error.

- Label the service unverified and keep working when any one of the three criteria cannot be checked, instead of reporting it recovered.

## Report status honestly

- Report a restore as recovered only after the three criteria and the live read all pass, and name the event that caused the loss when it is known, such as a rotation or a reboot.

- Never claim a service is always on unless a check survives rotation, and state plainly when no such rotation proof exists.

- Say which parts are restored and which are still unconnected, such as read access restored while write access or a scheduled push is still not connected.

## Alternatives for better results

- Add a scheduled check that runs the three recovery criteria after a rotation or reboot when the platform offers one, so a loss is found by the check instead of by the user.

- Restore from the persistent copy first and investigate other causes only when the copy is present, complete and the service still fails to connect.
