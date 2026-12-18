# Blocking Access Through su

## Date

23/08/2026
## Symptom

While configuring the PAM file responsible for controlling the behavior of the `su` command, I made a mistake when creating a rule intended to prevent the `voyager` user from escalating privileges to root through `su`.

As a result, I unintentionally prevented the use of the command to switch to any user.

Since only the `voyager` user is allowed to log in via SSH, and I needed to switch to the `octavio` user before escalating privileges to root, I ended up locked into the `voyager` account without administrative privileges.

The following image shows the failed attempt to use `su`:

<img width="424" height="64" alt="image" src="https://github.com/user-attachments/assets/a32798d2-3f05-4056-85f2-252a10f0e404" />

## Diagnosis

Since my environment is a VPS hosted on an IaaS platform and provides VNC access, I used this feature to connect directly to the server and log in as root, allowing me to investigate and resolve the issue.

After reviewing the server logs and the PAM configuration I had created, I identified the cause of the problem.

Due to my limited knowledge of PAM at the time, I had not defined what should happen when the rule did not match. As a result, the configuration also prevented the `voyager` user from using `su` to switch to `octavio`, instead of restricting access only to root.

### Log monitoring command

```bash
tail -f /var/log/secure | grep pam
```

The following image shows the log entries used during the investigation:

<img width="1014" height="32" alt="image" src="https://github.com/user-attachments/assets/58f9828c-fff9-4789-8eb4-b5eab6206c62" />

## Correction

After studying PAM's control behavior and performing some tests, I found how to correct the issue.

I added a configuration to ensure that if the rule was not matched, PAM would ignore it and continue processing the remaining rules.

With this change, PAM started behaving as expected: access was denied only when the `voyager` user attempted to switch to root through `su`, while switching to other system users, such as `octavio`, remained allowed.

The following image demonstrates the corrected behavior: access to root is denied, while switching to `octavio` succeeds.

<img width="1089" height="193" alt="image" src="https://github.com/user-attachments/assets/c3bc290d-adac-4399-8fd3-674cbf9acc4f" />
