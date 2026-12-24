# 03 · Production troubleshooting

## How I troubleshoot

**1. How do you troubleshoot an AEM production issue?**
> First I understand the scope: which URL, which users, since when, and what changed recently. Then I reproduce it and isolate the layer by following the request path. I compare Author and Publish to separate a content or code problem from a delivery problem. If Publish works but the site doesn't, I check the Dispatcher and the CDN. If only some users are affected, I check what's different for them, like permissions or IP address. I confirm with the logs, fix it, verify with the users, and then work on prevention.

**2. A page is not loading in production. What do you do?**
> I reproduce it, then check whether it works on Author and on Publish. If Author is also broken, it's content or code. If Publish is fine but the site isn't, it's the Dispatcher or the CDN. Then I confirm with the logs for that time and URL.

**3. How do you find the root cause quickly?**
> By isolating the layer. Following the request from the browser to the CDN, Dispatcher and Publish tells me where it breaks, so I don't have to guess.

**4. Tell me about an issue you isolated.**
> For the image 404s, Author and Publish both had the images, so I knew it was the Dispatcher. For a 403, only one region's users were affected, so I compared them with others and found their IP wasn't allowlisted.

## 4xx errors

**5. What do 4xx errors mean?**
> 4xx errors mean the request was not accepted. A 400 is a bad request, like wrong URL encoding or headers that are too large. A 401 means the user isn't logged in or the session has expired. A 403 means access is denied. A 404 means not found. For every 4xx, I ask which layer produced it.

**6. How do you troubleshoot a 403?**
> First I find out who is affected. If users are blocked before they even reach the login, it's usually the IP allowlist at the CDN. If they log in but an action fails, it's a missing permission in AEM. In my project, one region's authors got a 403 on production author: their users were fine, but their IP range was outside the allowlist, so we added the CIDR range.

**7. Why would AEM return 404 for a page that exists?**
> Three reasons: the page isn't published, the user doesn't have read permission, or a Dispatcher filter blocked the request.

**8. What is the difference between 401 and 403?**
> 401 means "who are you?": the user isn't logged in. 403 means "I know who you are, but you're not allowed."

## 5xx errors

**9. What do 5xx errors mean?**
> 5xx errors are server-side problems. A 500 usually means an exception in AEM, like an error in a component or Sling Model. A 502 means a proxy got a bad response from the backend, often while a Publish instance is restarting. A 503 means the service is unavailable, for example no healthy backend or a request that took too long. A 504 is a gateway timeout, when the backend is too slow.

**10. How do you troubleshoot a 500?**
> I check the error log at that time and read the stack trace. The last "Caused by" line and the first line from our own code show what failed.

**11. The site shows 503. What do you do?**
> I check the request log for the time taken and the error log for exceptions, and I check what changed recently. In my project, a regional team got a 503 after publishing a page. The page had too many containers and was too slow to render, so I re-authored it with fewer containers and advised the authors to keep pages light.

**12. A page is very slow. What do you check?**
> The request log shows how long AEM took for that URL. Then I look for the cause: a heavy page, a slow query or a slow external call.

## Logs

**13. Which logs do you use in AEM?**
> The error log shows exceptions and warnings, the request log shows every request with its status and response time, and the access log shows who requested what. The Dispatcher has its own logs for filter decisions and cache hits, and the CDN log shows client IPs, status and cache results.

**14. How do you get logs in AEM as a Cloud Service?**
> I download them from Cloud Manager, or tail them with the Adobe I/O CLI.

**15. How do you trace one request across layers?**
> I correlate the logs using the timestamp in UTC, the URL, the client IP and request IDs. I also check what changed recently, like a deployment or a publish.

**16. How do you read a stack trace?**
> I go to the last "Caused by" line. The first line from our own code shows the class and line that failed.

**17. Give an example of using logs.**
> For the 403, the logs gave me the client IP, which showed it was outside the allowlist. For the workflow issue, the error log showed a `cq:Workflow` exception, and the ingestion logs showed the cause.

## Root cause analysis

**18. How do you do a root cause analysis?**
> I first separate the symptom from the actual cause. Then I use the Five Whys: I keep asking why until I reach a cause we can act on, usually a missing process or check. Every conclusion must be backed by evidence, like log entries and timestamps. Then I define a corrective action to fix it now and a preventive action to stop it from happening again, and I document it for the team.

**19. What is the difference between a fix and a root cause fix?**
> A fix restores the service now. A root cause fix removes the reason it happened, so it doesn't happen again.

**20. Tell me about an incident and what you learned.**
> After a content ingestion, workflows and Manage Publication broke in production. The workflow definitions were missing, because empty rows in the path CSV had wiped them. We reverted and re-ingested to restore service. Then we introduced a peer review of the CSV before every ingestion, so it can't happen again.

**21. How do you prevent repeat incidents?**
> I add a preventive step after each incident. For example, a peer review of ingestion files after the workflow issue, and a monthly token refresh after an SMTP token expired.

## Incidents and priority

**22. What is the incident lifecycle?**
> Detect, log, prioritise, respond, investigate, fix or work around, verify with users, and close. For important incidents, a root cause analysis follows.

**23. What is the difference between an incident, a problem and a change?**
> An incident is an unplanned interruption, and the goal is to restore service quickly, even with a workaround. A problem is the underlying cause behind one or more incidents. A change is a planned modification that goes through approval.

**24. How do you prioritise issues?**
> By impact and urgency: how many users or sites are affected, and how fast it must be fixed. Production down with no workaround is the highest priority, P1.

**25. How do you handle a P1?**
> Restore service first, give regular updates even when there's nothing new, and do the root cause analysis after. When workflows broke after an ingestion, we reverted first, and the CSV review came afterwards as the preventive step.
