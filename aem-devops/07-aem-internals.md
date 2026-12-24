# 07 · AEM internals: Sling, OSGi, JCR, HTL

## Sling request processing

**1. What is Sling?**
> Sling is the web framework in AEM, and it's resource-based. It turns a URL into a content node, then uses that node's resource type to choose the script that renders it.

**2. How does AEM resolve a URL?**
> Sling splits the URL into the resource path, selectors, extension and suffix. It finds the content node at that path, then reads its `sling:resourceType` to decide which script renders it. It looks in `/apps` first, then `/libs`, and uses the selectors and extension to pick the most specific script. If none is found, it follows the resource super type. The HTL script renders the content and returns the response.

**3. What is a selector?**
> The part of the URL between the path and the extension, like `.teaser`. It's used to choose a different rendering of the same content.

**4. What is resourceSuperType for?**
> It lets a component inherit from another one. If Sling can't find a script for the component, it uses the super type's script.

**5. Why would an existing page return 404?**
> Sling can't find or read the resource: it isn't published, the user has no read permission, or the path is wrong.

**6. Give an example where Sling resolution mattered.**
> On preview, links without `.html` didn't open the right page, because Sling uses the extension to pick the HTML rendering. I added a Dispatcher rule to append `.html`.

## Sling Models

**7. What is a Sling Model?**
> A Sling Model is a Java class that maps content to an object the HTL script can use. It's annotated with `@Model` and adapts from a request or a resource. Annotations inject values: `@ValueMapValue` for dialog properties, `@ChildResource` for child nodes, and `@OSGiService` for services. A `@PostConstruct` method runs after injection for extra logic.

**8. How does a component get its data?**
> The dialog saves properties on the node, the Sling Model reads them, and HTL displays them.

**9. How do you extend a Core Component?**
> With a proxy component and the delegation pattern. My model uses `@Via(ResourceSuperType)` and overrides only what I need.

**10. A component renders nothing. Why?**
> If a required injection fails, the model isn't created and the component shows nothing. I check the logs, and use optional injection where values may be missing.

**11. Have you worked on components?**
> Yes. I fixed the List component's "Display as Teaser" option by updating the teaser delegate property, and upgraded the List from version 3 to version 4.

## Servlets and filters

**12. What is a Sling servlet?**
> A servlet handles a request directly in Java, for example to return JSON. It can be registered by resource type, with selectors and extensions, or by a fixed path.

**13. Resource type or path servlet: which is better?**
> Resource type, because it respects content permissions and works better with caching. Path-based servlets must also be allowed in the configuration and the Dispatcher.

**14. What is a Sling filter?**
> A filter runs code before or after requests, for example to add security headers. Its scope can be request or component level.

**15. A servlet returns 404. What do you check?**
> That its component is active, and that the Dispatcher allows the URL.

## OSGi

**16. What is OSGi?**
> OSGi is the module system inside AEM, running on Apache Felix. Code is deployed as bundles, which are JAR files that declare which packages they import and export. Components are classes managed by OSGi; they provide services and use other services through references.

**17. What are run modes?**
> Run modes let us give different configuration per environment and tier, for example `config.author.prod`. In the cloud we also use environment variables and secrets for environment-specific values.

**18. How do you manage configuration per environment in the cloud?**
> Run-mode folders plus Cloud Manager environment variables, using `$[env:NAME]` and `$[secret:NAME]` in the configuration.

**19. A bundle or component is not active. Why?**
> A bundle stuck in "installed" has a missing dependency. A component that's "unsatisfied" is missing a required service or configuration.

**20. Give an example of an OSGi configuration issue.**
> Form emails stopped because the mail service's SMTP token expired after 90 days of inactivity. I got a new token from the service account, updated the configuration, and we agreed on a monthly refresh. A better long-term setup is to keep that value as a Cloud Manager secret.

## JCR, Oak and queries

**21. What is the JCR?**
> The JCR is AEM's content repository: a tree of nodes with properties, and Apache Oak is the implementation. Each node has a type, like `cq:Page` or `dam:Asset`, and names can use namespaces that must be registered first. Binary files like images are stored in a separate blob store.

**22. A search is slow. Why?**
> Queries need an Oak index. Without one, Oak traverses the repository, which is slow and shows a traversal warning in the logs.

**23. How do you add an index in the cloud?**
> Custom indexes are deployed through the Cloud Manager pipeline, like code.

**24. Give an example of a JCR issue.**
> During migration we had namespace errors, because a custom namespace must be registered before content uses it. I registered it with Repoinit.

## Components and HTL

**25. What is an AEM component?**
> A reusable building block with an HTL script, a dialog for authors, and usually a Sling Model. Editable templates and policies control which components authors can use on a page.

**26. How does a component render?**
> Each component is included as a separate sub-request, and Sling finds its script by resource type. HTL loads the Sling Model with `data-sly-use`, and the model reads the properties the author saved in the dialog. HTL then outputs the HTML.

**27. What is HTL?**
> AEM's HTML template language. It's secure by default, because it escapes output automatically to prevent XSS.

**28. Why can too many components slow a page?**
> Every component is a sub-request, so a page with too many nested containers becomes slow to render. In my project, that caused a 503, and re-authoring the page with fewer containers fixed it.
