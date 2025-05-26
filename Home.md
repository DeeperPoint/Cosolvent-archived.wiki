# Welcome to the Cosolvent Project Wiki!



## [[Design Principles|Design Principles]]

## Initial Design Ideas

[[User Information Flow Design Concepts|User Information Flow Design Concepts]]

[[Ingesting Data|Ingesting Data]]

[[Metadata Self‐discovery|Metadata Self‐discovery]]

[[User Profile Approval Process|User Profile Construction and Approval Process]]

[[Build Critical Admin Functions Early|Build Critical Admin Functions Early]]

[[Support for Rich Questions|Support for Rich Questions]]


***

## Feature List

This section lists potential features that are more specific and detailed than the general design ideas. This list may change and evolve as we learn more about what does and doesn't work.

### Sample User Generator (PGP for now)
I have asked Mohamed to work on building a tool to generate a suite of test users. Our current plan is to crawl/scrape/find materials for a few real users that are viewable on the Internet. For the populations of farmers and buyers, that is pretty limited. So the next step would be to take those few examples as models and ask an LLM to construct fictitious users, buyers and logistics providers that resemble real ones. Hopefully, there will be no limit to the number of fake users we can generate. That will give PGP and Cosolvent a realistic test population. I want to keep this in PGP for now, because it might be good bait to interest funders. However, I would like it to be developed so that it is Cosolvent-aware. Then, I have the option of donating it easily to the Cosolvent project later on.
### A defined set of user and admin roles - I imagine a set of roles for the various users that a) reflect their interest in the system, and b) control what they can see and do in the system. Initial role set idea:
1. Anonymous visitor - can see profile galleries with restricted content
2. Registered user - can see profile galleries with the full standard set of info
3. User approved by another user (e.g., a buyer approved by a farmer) - can see additional farmer content (personal contact info, test reports, etc.) that farmer would normally want to hide from the public.
4. Additional roles with (possibly paid) privileges - e.g., ability to DM other users
5. Admins
6. Super-admins????
### A user interface where a user can assign each of their digital assets to be visible to other users by their roles. 
For example, a user can tag a photo or test report as only being visible to users they have direuser ctly approved. The LLM searches should enforce these restrictions.
### A "virtual user" which is a collection of normal users. 
upWork has an "agency" concept where a group of developers can form an agency and have one person deal with proposals, etc. The same dynamic will apply to farmers. Some overseas buyers may want to buy 100,000 metric tonnes of grain. No single farm can produce that much. However, 10 or 15 friendly farms in the same neighborhood could do so easily. Adil and Eren already know of several of these "marketing groups". I think the "groups" could behave mostly like individual farmer profiles, except that a viewer can drill down to see the individual farms inside the group.
### Provision for a rich admin panel
I expect that system admins may want considerable control over the site operation and we should plan for an admin interface design that is expandable and intuitive.

That is my list for now. The user test generator is probably the most urgent feature, so we can test the other ones as they are built.

***

## Foundation Tasks
### Establish Development Platform
* Select a cloud platform (AWS/GCP/Azure)
* Configure a Sandbox that all team members can access, with appropriate permissions
### Set and Maintain Site Standards
* Ensure localization is enabled throughou
* Ensure translation (probably with LLM)
* Ensure all web pages are as easily editable as possible
* All AI functions should be able to redirect to a new LLM easily
* other ???
### Design Resilient Infrastructure and Scaffolding
* Design for easy development deployment
* Design for cheap, easy development hosting
* Design for eventual scale up if site goes to production
### Microservices
* Build as much as possible using microservices (ideally all)
* Standardize allocation of languages to maximize developer flexibility (e.g., all front end in Node.js, all back end in Python)
### Organization
* Tasks are defined and assigned to named developers
* Organization directory has usable contact info
### Project Planning
* Design and document inital 2 or 3 sprints
* Every sprint and major task has defined deliverables and test criteria




