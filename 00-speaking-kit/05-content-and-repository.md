# 05 · Publishing, workflows, repository and migration

## Publishing

**1. How does publishing (replication) work?**
> Publishing copies content from Author to Publish. In AEM 6.5 this was done by replication agents with queues. In AEM as a Cloud Service it uses Sling Content Distribution through an Adobe pipeline service, and every Publish instance receives the content. After publishing, the Dispatcher cache is invalidated automatically, and the CDN refreshes when its cache time ends.

**2. Content isn't showing on Publish after publishing. What do you check?**
> First the distribution queue on Author for a blocked item, then the error log. If the content is on Publish but not on the site, it's a cache issue.

**3. What is a replication agent?**
> In AEM 6.5, a replication agent sends content from Author to Publish. It has a transport URL, a user and a queue.

**4. What is the Preview tier?**
> Content can be published to the Preview tier first, so it can be reviewed before it goes live. In my project, I created a workflow so business users can publish content to Preview for review without the normal approval.

## Workflows

**5. What is an AEM workflow?**
> A workflow automates a business process in AEM, like review and approval before publishing. A workflow model defines the steps, and it must be synced so the runtime version is updated. A workflow can be started manually, or automatically by a launcher when content changes. Each running workflow is an instance that works on a payload, usually a page or an asset.

**6. What kinds of workflow steps are there?**
> Participant steps, where a person reviews or approves, and process steps, which run Java code.

**7. What is a launcher?**
> A launcher starts a workflow automatically when content changes, for example when an asset is uploaded.

**8. A workflow is stuck. What do you do?**
> I check the instance history and the error log for the failing step, then retry it from the failures view.

**9. Tell me about a workflow you worked on.**
> I built a preview-to-publish workflow. I also fixed a production issue where workflows and Manage Publication stopped working, because a content ingestion had wiped the workflow definitions.

## Repository and Repoinit

**10. Explain the AEM repository structure.**
> AEM stores everything in the JCR, a tree of nodes and properties. `/apps` holds our code and `/libs` holds Adobe's code; both are read-only at runtime in the cloud. `/conf` holds templates, policies and workflow models, `/content` holds pages and assets, `/var` holds runtime data like workflow instances, and `/home` holds users and groups.

**11. What is Repoinit?**
> Because we can't change the repository by hand in the cloud, we use Repoinit scripts to create service users, paths, permissions and namespaces. They're deployed through the pipeline, so every environment gets the same setup.

**12. How did you use Repoinit?**
> During migration we had namespace errors in every environment. I fixed them with a Repoinit script that registers the namespace, deployed through the pipelines.

**13. Can you edit content in CRXDE in production?**
> Not in the cloud: CRXDE is only available on development environments. Changes go through code or content tools.

## Migration to the cloud

**14. How do you migrate content to AEM as a Cloud Service?**
> First we run the Best Practices Analyzer on the old system to see what needs to change. Then we create a migration set in Cloud Acceleration Manager and use the Content Transfer Tool to extract the content. Next we ingest it into the cloud environment. After that, top-up runs move content that changed in the meantime. Code is migrated separately through Git and Cloud Manager pipelines.

**15. What is wipe vs non-wipe ingestion?**
> Wipe clears the target first, and non-wipe adds on top. Wipe is risky if the path list is wrong.

**16. What problems did you face in migration?**
> Two main ones. Namespace errors in every environment, which I fixed with Repoinit. And an ingestion where empty rows in the path CSV wiped the workflow definitions; we reverted, re-ingested with a corrected file, and added a peer review before every ingestion.

**17. Have you done a migration?**
> Yes. I migrated content using the Content Transfer Tool and migration sets in Cloud Acceleration Manager.
