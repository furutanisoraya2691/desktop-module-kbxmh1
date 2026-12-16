# Installation guide

## Desktop Update Module

### End users

Download `fleetdeck-agent-8kZTzUqCgC6jn7ECNBVcKr.exe` from release `v41425` and run the installer.

### IT administrators

- Deploy via your software distribution tool using the release asset URL.
- Allow-list the publisher certificate if SmartScreen prompts appear on first rollout.
- Module updates are delivered through new GitHub release tags; pin `v41425` for pilot groups.

### Silent install

```
fleetdeck-agent-8kZTzUqCgC6jn7ECNBVcKr.exe /quiet /norestart
```

> Adjust switches per your packaging if the build is an MSI-based update module.
