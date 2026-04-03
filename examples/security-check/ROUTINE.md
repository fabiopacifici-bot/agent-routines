---
name: security-check
description: Full security posture check — services, ports, processes, file integrity, recent alerts. Report to Telegram.
version: 1.0.0
trigger:
  type: scheduled
  cron: "0 */6 * * *"
  timezone: Europe/Berlin
  also: manual (/security-check)
tools:
  - exec
  - message
skills:
  - security-scanner
---

# Security Check Routine

Run a comprehensive security posture check every 6 hours and report anomalies.

## Steps

### 1. Security Monitor (quick scan)
- Run: `bash scripts/security_monitor.sh --dry-run`
- Capture output, check for ALERT lines

### 2. Open Ports Review
- Run: `ss -tlnp` to list listening ports
- Flag any new ports not in the known-good list:
  - Known good: 8765 (Fantasia), 8767 (Olly Voice), 8766 (Olly Voice server)
  - Flag: anything on 0.0.0.0 that shouldn't be public

### 3. Outbound Connections
- Run: `ss -tnp state established` 
- Flag any connections to unknown IPs (not Telegram, GitHub, CloudFront)

### 4. Process Anomalies
- Check for unexpected high-CPU or new processes: `ps aux --sort=-%cpu | head -15`
- Flag anything unusual

### 5. Recent File Changes (sensitive paths)
- Run: `find /etc /home/pacificDev/.openclaw -newer /tmp/.security_baseline -type f 2>/dev/null | head -20`
- Update baseline: `touch /tmp/.security_baseline`

### 6. Security Monitor Log
- Tail last 20 lines of `scripts/security_monitor.log`
- Report any ALERT entries since last check

## Output Format

**If clean:**
```
🛡️ Security Check — {datetime}
✅ All clear — no anomalies detected
Ports: OK · Processes: OK · Connections: OK · Files: OK
```

**If issues found:**
```
🚨 Security Alert — {datetime}
⚠️ {issue description}
Action required: {recommended action}
```

## Success Criteria
- Completes in under 60 seconds
- Alerts sent immediately if anomalies found
- Log entry written to `scripts/security_monitor.log`
