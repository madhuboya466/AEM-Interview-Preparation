# 06 · DevOps and deployment

## Git and branching

**1. What branching strategy do you use?**
> Developers create a feature branch from develop, push their changes and open a pull request, which is reviewed before merging. Develop is deployed to the dev or QA environment for testing. For a release, we create a release branch, which goes to Stage and then to Production after approval. Urgent fixes go on a hotfix branch from main, and are merged back so nothing is lost.

**2. How does code move to production in your project?**
> We work with release branches and promote changes from QA to Stage and then to Production through Cloud Manager pipelines.

**3. What is a merge conflict, and how do you fix it?**
> It happens when two branches change the same lines. I edit the file to keep the right content, commit, then rebuild and retest.

**4. How do you handle a hotfix?**
> I create a hotfix branch from main, fix and test it, release it, and merge it back into develop so the fix isn't lost.

## Jenkins

**5. Explain Jenkins.**
> Jenkins is a CI/CD server. The controller schedules jobs, and agents run the builds. A pipeline is defined in a Jenkinsfile with stages like checkout, Maven build and test, and deploy. Passwords and tokens are kept in the Jenkins credentials store, not in the code.

**6. How do you trigger a build?**
> By a webhook from Git, by SCM polling on a schedule, by a timer, or manually.

**7. What is the difference between polling and a webhook?**
> Polling checks Git on a schedule. A webhook is Git telling Jenkins immediately. You should use one, not both.

**8. A build fails. What do you do?**
> I read the console output from the first error, not the last line.

**9. A pipeline ran several times for one change. Why?**
> In my project, dev pipelines ran several times because the synced commit in the destination repository was treated as a new commit and started the pipeline again. I updated the pipeline setup so one change triggers one run.

## Maven and project structure

**10. What is Maven?**
> Maven is the build tool for AEM projects. The `pom.xml` defines dependencies, plugins and modules, and the lifecycle runs compile, test, package, verify and install.

**11. Explain the AEM project structure.**
> `core` has the Java code, `ui.apps` the components, `ui.config` the OSGi configurations and Repoinit, `ui.content` initial content like templates, `ui.frontend` the CSS and JavaScript, `dispatcher` the Dispatcher config, and `all` packages everything for deployment. In the cloud, code packages are immutable and content packages are mutable, and they must not be mixed.

**12. A Maven build fails. What do you check?**
> Common causes are a missing dependency, the wrong Java version or failing tests. I check `dependency:tree`, the repository settings and the Java version.

## Cloud Manager pipeline

**13. How do you deploy to AEM as a Cloud Service?**
> All code goes through Cloud Manager pipelines. The production pipeline takes code from Git, builds it with Maven and runs unit tests, then runs a code quality scan. It builds an image with our code and the current AEM release and deploys it to Stage, where tests run. After approval, the same build goes to Production with a rolling deployment, so there's no downtime.

**14. What happens if the code quality check fails?**
> Critical issues stop the pipeline. Important ones can be overridden by an approver.

**15. What pipeline types are there?**
> Full-stack for everything, web-tier config for Dispatcher only, front-end for CSS and JavaScript, and config pipelines for CDN rules.

**16. How is an RDE deployed?**
> With the Adobe I/O CLI, not a normal pipeline, so it takes seconds.

**17. Why is the same build deployed to Stage and Production?**
> So that what goes live is exactly what was tested on Stage.

**18. What have you done with pipelines?**
> I created pipelines for RDE, QA and Stage and worked with Adobe's pipelines. I deployed Dispatcher and Repoinit changes through them.

## Releases and rollback

**19. How do you manage production releases?**
> A production release goes through change control. We prepare a change request with the scope, test evidence from QA and Stage, the deployment window, the approvers and a rollback plan. After deployment we validate key pages, forms, publishing and the logs for new errors.

**20. How do you roll back in AEM as a Cloud Service?**
> There's no one-click rollback for code, so we redeploy the previous version from Git through the pipeline. Content issues are fixed by restoring or re-running the content steps.

**21. QA works but Stage fails. Why?**
> I compare what's different: the commit, environment variables, run-mode configs, content and data.

**22. Give an example of recovering from a bad change.**
> When an ingestion broke workflows in production, we reverted to the last good state and re-ran it with a corrected file. Then we added a review step before every ingestion.
