# DSH Resource Platform v1.1.0

DSH 0.3.0-rc.1 compatibility release. Tested on DSH 0.2.1-rc.5 and 0.3.0-rc.1; React 18/19 peer ranges; host tools still pass with DSH 0.3 packages.

## hardware-guard 1.0.2

Host hardware detection, pressure guardrails, guarded sandbox execution,
bounded incidents, cleanup probe and disk cleanup UI.

## resource-allocation 1.0.5

Session-owned managed long-task runs, optional project/task labels, orphan
observation, stop actions and read-only queue/policy tools. Queue enqueue no
longer requires a registered project/task; session-local labels use the
host-derived fallback quota.

## resource-allocation-ui 1.0.6

Resources tab with current/other session ledger, process lookup and the disk
cleanup card.

## Install

```sh
dsh plugin --profile web add hardware-guard-1.0.2.tgz
dsh plugin --profile web add resource-allocation-1.0.5.tgz
dsh plugin --profile web add resource-allocation-ui-1.0.6.tgz
```

Restart DSH after installing. If you previously inserted the
`resource-allocation-ui` row manually, remove it first; the UI package now
ships its own bundle patch. See `UPGRADE.md`.

## License

MIT.
