## A Prescriptive Approach

The Design-System offers a <u>prescriptive</u> approach towards web design and development. With an integrated pipeline of web-technologies, this solution will accompany the stakeholder through all the steps of the development cycle, with the goal of delivering accessible, scalable, and easy-to-maintain web applications.
<br><br>

## Problem Statement

Within a business reality that requires many websites and web applications to be created, managed, and maintained over long periods of time, several business and technological challenges arise:
* How do we standardize our web development process for new applications/websites?
* How do we reduce the many different technologies that permeate our existing application base?
* How do we reduce the learning curve associated with emerging technologies for our developers/designers?
* How do we synchronize parallel development efforts of different website and web applications?
* How do we ease problem-solving, debugging, and customer-support?
* How do we provide more value to the customer?
* Where is the industry at the moment?
* Where will the industry be in 5 years, and where will our applications be then?
* and many more...

Furthermore, within a Government organization, additional requirements need to be addressed:
* How do we comply with government accessibility regulations (508)?
* How do we comply with federal requirements towards data analytics?
* What are the federal privacy & security policies?
<br><br>

## Why not USWDS

Being a government organization that needs to solve the issues above, the logical decision would be to fully adopt tools and frameworks already provided by some third-party government agency specialized with solving the issue at hand. In the case of web-application development, the perfect candidate would appear to be the [U.S. Web Design System (USWDS)](https://designsystem.digital.gov/).

Although this may make sense from a perspective of: "If it's provided by the government, we are sure to make the right decision.", this interpretation will prove to be naïve when faced by some of the more scalability-related challenges listed above. 

It became evident in no-time, that despite being a government vetted solution, USWDS lacks the ecosystem, community, popularity necessary to be able to rely on this technology in the years to come. The most concerning problems were:
* A small community leads to scarcity of articles online discussing the technology, or problems with its implementations (e.g., Stack-Overflow)
* A small community makes it harder to browse for detailed documentation outside the official website
* USWDS integrations with other software (e.g. USWDS + Drupal) are backed-up by a too small community of developers. This makes it risky to adopt these integrations, as they could become obsolete/unstable/vulnerable any time, if the maintainers stop working on their product
* Whether USWDS would be back-compatible or not, in case of updated to their codebase
* How long the LTS would be for each of their version branches
* Being a federal adoption and adaptation to W3C standards, USWDS lags behind the evolution of the underlying technology and industry
* Developers and Designers would have to learn and work in parallel between the most widely used technologies in the industry as well as USWDS, effectively doubling the efforts, rather than reducing them.
<br><br>

## Solution
<img src="https://github.com/OER-WEB-TEAM/design-system--drupal-theme/assets/56647386/3d1f68b6-2e73-490b-829e-3d4dd3ae6501" align="right" />

Being a government organization, we must comply with some of the regulations and design principles outlined on USWDS. Therefore, we've decided to adhere to such regulations for everything that concerns visual aspects of a website (UI), user experience (UX), its accessibility features, etc. At the same time, however, we have agreed on not using their codebase, and instead use a more widespread technology for the development of our Design-System.

This strategy is actually discussed on USWDS itself, under the section "[Adopt USWDS Incrementally](https://designsystem.digital.gov/how-to-use-uswds/#adopt-uswds-incrementally)". Our codebase of choice will be powered by Bootstrap, which we will use to implement the guidance, and design principles outlines on the USWDS website.

Bootstrap is a very popular open-source CSS framework, that has been around for over a decade now. It has permeated the market, and fundamentally changed the way developers and designers approach the problem of standardizing web applications. By using Bootstrap as our codebase we introduce several benefits:

<img src="https://github.com/OER-WEB-TEAM/design-system--drupal-theme/assets/56647386/e75f03fd-8e0a-4bdd-9be7-464263e23738" align="right" />

* The huge popularity of the framework reduces the associated learning-curve: most developers/designers are already somewhat familiar with it.
* Having a large community makes it easier to find articles, documentations, and custom implementations.
* Large groups of developers maintain Bootstrap integrations with other software, making it more reliable/stable/secure on the long run.
* Bootstrap fundamental structure has always been back-compatible, reducing the risk of breaking software that goes through update processes.



Find on [this article](https://www.wappalyzer.com/compare/uswds-vs-bootstrap/) a comparison between USWDS and Bootstrap.


