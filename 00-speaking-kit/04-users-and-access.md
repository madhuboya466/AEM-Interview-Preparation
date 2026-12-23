# 04 · Users, groups and access

## How access works

**1. How does user management work in AEM as a Cloud Service?**
> Access works in two layers. The first layer is login: users sign in through Adobe IMS, and the Admin Console product profiles decide which environments they can access. The second layer is inside AEM: users belong to groups, and permissions on content paths, called ACLs, decide what they can read, edit or publish. There can also be a network layer in front: the IP allowlist at the CDN. So for an access issue, I check the network, then the login, then the AEM permissions.

**2. A user can't log in to Author. What do you check?**
> First the IP allowlist, in case they're blocked at the network. Then the product profile in Admin Console, to see if they have access to that environment.

**3. A user logs in but can't see a site or edit a page. Why?**
> That's the second layer: their groups and the permissions on that content path in AEM.

**4. How did you set up access for authors?**
> I set up access for country authors and approvers for all of our sites. Login access came through Admin Console, and inside AEM I created groups per country and role, with permissions on that country's content.

## Permissions and least privilege

**5. How do AEM permissions work?**
> Permissions are access control entries on repository paths: a user or group, allow or deny, and privileges like read, modify, create, delete and replicate. They're inherited down the content tree, and a rule on a deeper path overrides the one above it. At the same node, rules for a user win over rules for a group.

**6. What is least privilege?**
> Each person gets only what their role needs. For example, authors can edit their own country's content, and only approvers can publish it.

**7. Why give permissions to groups and not to users?**
> It's easier to manage and audit. When someone changes role, you change their group membership, not the permissions.

**8. How do you check a user's permissions?**
> In Tools, Security, Permissions. I can see the effective permissions and test a privilege on a path.

**9. How did you design access for authors and approvers?**
> Our country authors had edit rights only on their country's content, and approvers handled publishing through the approval workflow.

## Service users

**10. What is a service user?**
> A service user is a technical user that code uses to read or write content, instead of an admin session. We create it and its permissions with a Repoinit script, and map our code bundle to it with a service user mapping configuration. Then the code gets exactly those permissions. This follows least privilege and is required in AEM as a Cloud Service.

**11. Why not use admin in code?**
> For security and least privilege. Admin sessions are also not allowed in the cloud.

**12. Code fails with a LoginException. What do you check?**
> That the service user exists and the service user mapping is correct. If either is missing, the code can't get a session.

**13. Have you worked with Repoinit?**
> Yes. I used Repoinit to register a namespace across all environments during our migration. Service users are created the same way.

## Troubleshooting a 403

**14. How do you troubleshoot a 403 on Author?**
> First I find out who is affected, because that points to the layer. If users are blocked before reaching the login, I check the IP allowlist at the CDN. If the login fails or the environment isn't available, I check the product profile in Admin Console. If they log in but an action fails, I check their groups and permissions on that path. After the fix, I ask the user to test and confirm.

**15. Tell me about a 403 you solved.**
> Only one region's authors were getting a 403 on production author. Their AEM permissions were fine, but the logs showed their IP wasn't in the allowlist. I added their CIDR range, and they could log in.

**16. An author can't publish. What do you check?**
> It's a permission issue: either they don't have the replicate privilege, or they're supposed to use the approval workflow.

**17. A form POST returns 403. Why?**
> Usually a missing CSRF token, or the servlet doesn't allow that user.
