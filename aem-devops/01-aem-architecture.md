# 01 · AEM architecture and request flow

## What AEM is: Author and Publish

**1. What is AEM?**
> Adobe Experience Manager is an enterprise content management system for websites and digital assets. It has two main tiers: Author, where authors create, edit and approve pages, and Publish, where approved content is delivered to visitors. When an author publishes a page, AEM copies it from Author to Publish. In front of Publish we have the Dispatcher for caching and security, and a CDN for fast global delivery.

**2. What is the difference between Author and Publish?**
> Author is where content authors create, edit and approve pages and assets. Publish is where the approved content is delivered to website visitors. When a page is published, AEM copies it from Author to Publish.

**3. Why do we need separate Author and Publish?**
> Author is for creating and approving, and Publish is for delivery. Keeping them separate protects drafts from visitors and lets Publish scale for traffic.

**4. How is AEM used in your project?**
> In my project we run many country sites on AEM as a Cloud Service. Authors and approvers work on Author, and the live sites are served from Publish through the Dispatcher and Adobe's CDN.

## The request flow

**5. What happens when a user opens an AEM page?**
> The request starts in the browser, and DNS sends it to the CDN. The CDN returns a cached copy if it has one; if not, it forwards the request to the Dispatcher. The Dispatcher checks its filter rules and its cache, and only on a cache miss sends the request to Publish. Publish renders the page using Sling and the content in the JCR repository. On the way back, the Dispatcher and the CDN cache the response, so most visitors never reach Publish.

**6. Where is caching done in AEM?**
> Caching happens in two places: the CDN and the Dispatcher. The CDN caches at the edge, close to users, and the Dispatcher caches in front of Publish. On a miss at both, Publish renders the page, and both caches store the response for the next visitor.

**7. Where can a request be answered without reaching Publish?**
> At the CDN, if it has a cached copy, and at the Dispatcher, if its cache has the page. The Dispatcher can also reject a request with its filter rules, so it never reaches Publish.

**8. What does Publish do?**
> Publish serves the live site. Sling finds the content in the JCR repository for the requested URL and renders it into HTML.

**9. Give an example of using the request flow to debug.**
> When images were returning 404 on our live site, I followed this chain. The images existed on Author and on Publish, so the problem had to be in front of Publish, and I found it in the Dispatcher filter.

## AEM as a Cloud Service vs AEM 6.5

**10. What is the difference between AEM 6.5 and AEM as a Cloud Service?**
> AEM 6.5 runs on servers that the customer or Adobe Managed Services maintains, with upgrades done as projects. AEM as a Cloud Service is run by Adobe on containers that scale automatically and receive updates continuously. In the cloud, code is part of an immutable image, and the only way to deploy is through Cloud Manager pipelines. Replication agents are replaced by Sling Content Distribution, and users log in through Adobe IMS. There is also a Preview tier for reviewing content before it goes live.

**11. Why can't you install a package in production through Package Manager in the cloud?**
> Because in AEM as a Cloud Service, code is part of an immutable image, so `/apps` and `/libs` can't be changed at runtime. The only way to deploy code is through Cloud Manager pipelines.

**12. What are the benefits of the cloud version?**
> Adobe runs it, so there are no upgrade projects: updates arrive continuously. It scales automatically on containers. Deployments always go through a tested pipeline, and there's a Preview tier to review content before it goes live.

**13. What is the Preview tier?**
> Preview is a separate tier in AEM as a Cloud Service where content can be published for review before it goes live on Publish.

**14. Have you worked on AEM as a Cloud Service?**
> Yes, my recent work is on AEM as a Cloud Service. We migrated content from on-premise, and I fixed migration issues like namespaces with Repoinit, because in the cloud you can't change the repository structure by hand.

## Cloud Manager and environments

**15. What is Cloud Manager?**
> Cloud Manager is Adobe's self-service portal for AEM as a Cloud Service. A program has environments: development, stage, production, and Rapid Development Environments for quick developer testing. Cloud Manager runs the CI/CD pipelines that build, test and deploy code. It's also where we manage custom domains, SSL certificates, IP allowlists, environment variables and log downloads.

**16. What is an RDE?**
> A Rapid Development Environment is a cloud environment where developers can deploy and test changes quickly, without running the full pipeline.

**17. How do you get AEM logs in the cloud?**
> From Cloud Manager: I download them per environment and service, or tail them live with the Adobe I/O CLI.

**18. What have you done in Cloud Manager?**
> I used Cloud Manager for SSL certificates, domain mapping, IP allowlisting with CIDR ranges, and pipelines for RDE, QA and Stage.
