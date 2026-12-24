# 09 · Support process and customer handling

## The support case lifecycle

**1. Explain the support case lifecycle.**
> A case starts when the customer reports an issue. I triage it, set the priority based on impact, and turn the report into a clear problem statement with the environment, URLs, time and impact. Then I investigate: I reproduce it, isolate the layer and collect evidence like logs. The result is either a solution or workaround, or an escalation to engineering if it's a product defect. I close the case only after the customer confirms, with a short summary and a knowledge article if it helps others.

**2. How do you handle a new case?**
> I triage it and set the priority, then write a clear problem statement: what's broken, where, since when, and the impact.

**3. When do you close a case?**
> Only after the customer confirms it's solved, with a short summary of the cause and the fix.

**4. Have you followed a process like this?**
> Yes. In my project I followed the same steps for production issues: understand the scope, reproduce, find the layer, fix, confirm with the users, and share what we learned.

## Priority, SLA and ownership

**5. How do you decide priority?**
> By business impact and urgency. P1 is critical, like a production site down with no workaround. P2 is a major function badly affected, P3 is a partial issue with a workaround, and P4 is a question or minor issue.

**6. What is an SLA?**
> The SLA defines how quickly we must respond and how often we update the customer, based on the priority and the support contract.

**7. What does case ownership mean?**
> As the case owner, I'm responsible until the case is closed, even when engineering or other teams are working on it. I track every open action and keep the customer informed.

## Escalation

**8. When do you escalate to engineering?**
> When the issue is a product defect, when it needs platform access I don't have, or when a P1 is not progressing.

**9. How do you know it's a product bug and not customer code?**
> I check that it's reproducible without the customer's custom code, and that it differs from the documented behaviour.

**10. What do you include in an escalation?**
> A clear title, the customer impact, environment and versions, exact steps to reproduce, expected versus actual results, logs with timestamps, and what I've already ruled out.

**11. What do you do while engineering works on it?**
> I stay the owner, give the customer a workaround if possible, and update them regularly.

## Customer communication

**12. How do you communicate during an incident?**
> I acknowledge the issue quickly and restate it, so the customer knows I understood the impact. In every update I say what I checked, what I found, what I'll do next, and when the next update will come. I'm honest about what I don't know yet.

**13. How do you explain a technical issue to a non-technical person?**
> Simple words first, technical detail after. For example: "The images were published correctly, but the web server's security rules only allowed lowercase file extensions. Your images use uppercase JPG, so they were blocked. We updated the rule, and they load now."

**14. How do you handle an angry customer?**
> I listen first, acknowledge the impact, and focus on the next concrete action.

**15. The customer wants a fix today, but it's not possible. What do you say?**
> I explain what's possible now, offer a workaround, and give a clear time for the next update.

## Knowledge and prevention

**16. How do you share knowledge?**
> After solving a case, I check whether it can help others. I write a knowledge article, keep clear case notes so a colleague can take over, and share lessons with the team.

**17. What makes a good knowledge article?**
> The symptom in the customer's words, the cause, the resolution and any workaround, so the next person finds it quickly.

**18. How do you prevent repeat issues?**
> After incidents, I add preventive steps and share them. In my project: a peer review of the migration CSV, guidance to authors to use fewer containers, and a monthly token refresh.
