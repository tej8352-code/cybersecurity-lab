# AI-Assisted SSH Log Investigation

## Objective

Use a locally running AI model to analyze synthetic SSH authentication logs and identify potentially suspicious login activity.

## Tools Used

- Kali Linux
- Ollama
- Llama 3.2 3B
- Linux Terminal

## Investigation Activities

1. Created a synthetic SSH authentication log file.
2. Examined failed authentication events.
3. Identified source IP addresses.
4. Examined successful authentication events.
5. Asked the local AI model to summarize the log findings.
6. Reviewed AI-generated findings for accuracy.

## Investigation Questions

- Were there repeated failed login attempts?
- Which source IP generated the failed attempts?
- Were there successful authentication events?
- What additional evidence would be required?
- What defensive investigation steps are appropriate?

## Security Analysis

Repeated failed SSH authentication attempts can indicate password guessing or other authentication problems.

However, failed login attempts alone do not prove malicious activity.

Additional investigation should consider timestamps, account ownership, authorized access, source reputation and surrounding system events.

## Conclusion

This practical demonstrated how a local AI language model can assist with preliminary SSH log analysis and support cybersecurity investigation workflows.

**Important:** AI-generated conclusions must be verified against the original evidence.
