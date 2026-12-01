# INC-001 – Apache default page instead of the shop 

| Field | Value |
|-------|-------|
| Date | 2026-12-01 |
| Reported by | <user1 / user> |
| Priority | P1 / P2 / P3 / P4 |
| Affected service | <service / host> |
| Lab environment | <test host> |
| Time to resolve | <30> |

## 1. Symptom (what the user saw)
<Apache default page instead of the shop >

## 2. Investigation (what I checked, in order)
| # | Check | Command | Finding |
|---|-------|---------|---------|
| 1 | Recreate the problem | curl -s localhost | head -5 | yes , apache welcome page was displayed |
| 2 | Who Owns the port |sudo ss -tlnp | grep :80 | |

## 3. Root cause
<One or two sentences. The real cause, not the symptom.>

## 4. Fix applied
```bash
# exact commands
```

## 5. Verification
<How I proved it works – including after a reboot/restart.>

## 6. Prevention / follow-up
- <What stops this happening again: monitoring, change control, automation…>

## 7. What I learned
- <one or two lines>
