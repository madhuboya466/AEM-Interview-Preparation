# My project stories

Questions about your real project work, with answers you can say in about 45 seconds.

**1. Tell me about a 403 issue you solved.**
> Authors from one region were getting a 403 error on the production author, while other authors were fine. I first checked their access in AEM, their groups and permissions, and confirmed the users were migrated to the cloud; all of that was correct. Then I checked the logs and found their requests were coming from an IP address that was not in the Cloud Manager IP allowlist. I got the correct CIDR range for their network, added it to the allowlist, and asked the users to test, and access worked. The lesson was to always check both layers, AEM permissions and network access, when only some users are affected.

**2. Tell me about a 404 issue you solved.**
> Some images were not loading on the live site and returned 404. I checked that the image was present on Author and on Publish, and it was, so the problem had to be in front of Publish, in the Dispatcher. The images used an uppercase `.JPG` extension, and the Dispatcher filter only allowed lowercase extensions, so the Dispatcher blocked them. I allowed the extension in the filter rules and deployed the change, and the images loaded. Later I fixed the same issue for an `.xlsx` file.

**3. What was the most challenging incident you handled?**
> After a content ingestion during our migration, workflows and Manage Publication stopped working in production. I checked the logs and found a `cq:Workflow` content violation exception, then went through the ingestion logs. The CSV file with the migration paths had empty rows, and that caused the ingestion to wipe out the workflow definitions. We reverted to the last good version, ran the ingestion again with a corrected file, and verified that workflows and publishing worked. To prevent it, we started a peer review of the CSV file before every ingestion.

**4. Tell me about a 503 or performance issue.**
> A regional team reported a 503 error on the live site after publishing a page. I checked the logs, confirmed the page was published, and checked it on Publish, where it wasn't loading. The page had too many containers, so rendering made too many calls and the request was too slow. I removed the unnecessary containers, re-authored the page and published it again, and it worked. Then I advised authors to use the minimum number of containers on a page.

**5. Tell me about an integration or configuration issue.**
> Emails from AEM stopped being delivered. I found that the SMTP authentication token had expired after 90 days of inactivity. I logged in with the service account, generated a new token and updated it in the configuration, and emails started working again. To stop it happening again, we agreed to refresh the token every month.

**6. What issues did you face during the cloud migration?**
> We had namespace issues across RDE, QA, Stage and Production. The migrated content used a custom namespace that didn't exist in the cloud repository, and in AEM as a Cloud Service you can't create it manually. So I added a Repoinit script that registers the namespace and deployed it through the pipelines to every environment. After that the content migrated correctly, and every environment had the same setup.

**7. Tell me about a Dispatcher rewrite you did.**
> On the cloud preview environment, links on a page weren't navigating to the correct page. The links didn't include the `.html` extension, which AEM needs to render the page. I created a Dispatcher rewrite rule that adds `.html` for the site's content paths, and after deploying it, the links worked.

**8. How did you handle domains and SSL for go-live?**
> I added and updated the SSL certificates in Cloud Manager, and worked with the network team to point the internal and external DNS records to Adobe's CDN. Then I configured the domain mapping in Cloud Manager and the Dispatcher configuration, so each domain reached the right site content across RDE, QA, Stage and Production.

**9. How did you migrate content to the cloud?**
> I migrated content from on-premise AEM to AEM as a Cloud Service. I used the Content Transfer Tool and created migration sets in Cloud Acceleration Manager, then ran extraction and ingestion. During this work I also fixed namespace issues with Repoinit and recovered from an ingestion problem caused by a bad path file.

**10. Tell me about a CI/CD issue you fixed.**
> Our dev pipelines were being triggered several times for a single change. When the code was synced into the destination repository, that repository treated the synced commit as a new commit and started the pipeline again. I updated the dev pipeline setup so one change triggers only one run.

**11. How did you set up users and permissions?**
> I created users and groups for country authors and approvers across our sites. Users get access to the environment through Adobe's Admin Console, and inside AEM I used groups per country and role, with permissions on that country's content. Approvers are part of the approval workflow, so authors create content and approvers control what's published.

**12. Have you worked on AEM development?**
> Yes. I fixed the List component's "Display as Teaser" option by updating the teaser delegate property and upgrading the List component from version 3 to version 4. I also built a form with the core form container, where users get a confirmation email and business users receive submissions by BCC.

**13. Have you built a workflow?**
> Yes. I created a workflow so business users can publish content to the Preview tier for review without the normal approval.

**14. What pipelines have you worked with?**
> I created deployment pipelines for RDE, QA and Stage, and worked with Adobe's Cloud Manager pipelines.

**15. How do you prevent incidents from happening again?**
> After each incident I add a preventive step. A peer review of the ingestion CSV after the workflow issue, guidance to authors to use fewer containers after the 503, and a monthly token refresh after the email issue.
