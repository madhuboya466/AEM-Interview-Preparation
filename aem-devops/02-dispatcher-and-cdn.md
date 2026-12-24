# 02 · Dispatcher and CDN

## What the Dispatcher does

**1. What is the Dispatcher?**
> The Dispatcher is Adobe's module for the Apache web server, and it sits in front of AEM Publish. It has three jobs. First, security: filter rules allow only the URLs we expect and block everything else. Second, caching: it stores rendered pages and files, so Publish does less work and pages load faster. Third, URL handling: virtual hosts and rewrite rules map domains to the right site and handle redirects.

**2. Why do we need the Dispatcher if we have a CDN?**
> The CDN caches at the edge, but the Dispatcher also protects Publish with filter rules and handles URL rewrites close to AEM.

**3. How is the Dispatcher configured in the cloud?**
> In AEM as a Cloud Service, the Dispatcher configuration is kept in Git with the project code and deployed through Cloud Manager pipelines.

**4. What have you done with the Dispatcher?**
> I worked on our Dispatcher configuration for domain mapping across RDE, QA, Stage and Production. I added a rewrite rule to append `.html` to links so preview links worked, and I fixed filter rules that blocked `.JPG` images.

## Filter rules

**5. How do Dispatcher filters work?**
> Filter rules decide which requests are allowed to reach Publish. The best practice is to deny everything first and then allow only the paths, extensions and selectors the site needs. The rules are checked in order, and the last matching rule wins. When a request is denied, the Dispatcher returns a 404. The patterns are also case-sensitive, so `jpg` and `JPG` are different.

**6. Why does a blocked request show 404 and not 403?**
> Because the Dispatcher answers denied requests with a 404. So it looks like the page is missing, even though it exists on Publish.

**7. Content is on Publish but not on the website. Why?**
> One common reason is a Dispatcher filter blocking the request. It can also be a cached old copy at the Dispatcher or the CDN, or a wrong rewrite rule.

**8. How do you secure AEM Publish?**
> With Dispatcher filters: deny everything first, then allow only what the site needs. Paths like `/crx` and `/system` must stay blocked.

**9. Tell me about a filter issue you fixed.**
> Images with an uppercase `.JPG` extension were returning 404 on our live site. They existed on Author and Publish, so I checked the Dispatcher and found the filter only allowed lowercase extensions. I allowed the extension, and the images loaded. We found the same issue with `.xlsx` files.

## Caching and invalidation

**10. How does Dispatcher caching work?**
> The Dispatcher caches responses as files on disk. On a cache miss, it gets the page from Publish and stores it; after that, it serves the file directly. When content is published, the cache is invalidated using a `.stat` file, so older cached files become stale and the next request gets a fresh copy. In AEM as a Cloud Service, this invalidation happens automatically on publish.

**11. What is cache invalidation?**
> When content is published, the Dispatcher updates a `.stat` file. Cached files older than it are treated as stale, and the next request fetches a fresh copy from Publish.

**12. Why might a page with `?id=1` not be cached?**
> Requests with query strings, and requests without an extension, are usually not cached by the Dispatcher.

**13. What is statfileslevel?**
> It sets how deep the `.stat` files go, so publishing in one site doesn't invalidate the cache of other sites.

**14. Have you tuned Dispatcher cache rules?**
> Not in depth. But when debugging content issues, I check whether the problem is a cached copy, for example by adding a query string, which bypasses the Dispatcher cache.

## CDN

**15. What does the CDN do in AEM as a Cloud Service?**
> Every environment includes an Adobe-managed CDN. It terminates SSL, applies IP allowlists and traffic rules, and caches content close to users, based on the Cache-Control headers, for a time called the TTL.

**16. I published, but I still see old content. Why?**
> There are two caches. The Dispatcher cache is cleared on publish, but the CDN keeps its copy until the TTL ends. So I check the response headers, such as Age and Cache-Control, to see if it came from the CDN cache.

**17. How do you check if a page is cached?**
> I check the response headers: Age, Cache-Control and the cache status. I can also add a query string to bypass the Dispatcher cache.

**18. What have you done on the CDN side?**
> For go-live I worked on SSL certificates, DNS pointing to Adobe's CDN, and IP allowlists.

## Going live: domain, SSL, DNS and IP allowlist

**19. How do you set up a custom domain in AEM as a Cloud Service?**
> First I add the SSL certificate in Cloud Manager, then add the domain and map it to the environment. The network team points the DNS record to Adobe's CDN. In the Dispatcher, the virtual host and rewrite rules map the domain to the correct site content. If the environment should be private, we add an IP allowlist.

**20. What is IP allowlisting?**
> It restricts access to an environment to a list of IP ranges, set in Cloud Manager using CIDR ranges. A request from an IP outside the list gets a 403 at the CDN, before it reaches AEM.

**21. What is CIDR?**
> A way to write an IP range. `/24` means 256 addresses, and `/32` means one address.

**22. The site works on the Adobe URL but not on our domain. What do you check?**
> I check DNS, the certificate, the domain mapping in Cloud Manager, and the Dispatcher virtual host.

**23. Have you done a go-live setup?**
> Yes, I did this setup for our sites: certificates, domains, DNS with the network team, and Dispatcher mapping. I also solved a 403 for one region's authors whose IP range was missing from the allowlist.
