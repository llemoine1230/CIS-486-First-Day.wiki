# Reflection on Learning GitHub Workflow and Handoffs

A memorable moment of setting up my Node app was learning to create an issue and merge new code. We had an assignment to create an issue, check out a new branch related to the issue, make code changes, open a pull request, and merge the pull request. I had personally never done this, so this was such an interesting thing for me to learn. This was just a small example of what developers do on a daily basis. According to [Queen (2024)](https://www.crowdstrike.com/en-us/cybersecurity-101/cloud-security/continuous-integration-continuous-delivery-ci-cd/), “Code changes from multiple developers are merged into one source and are usually automatically tested as they are committed.” 

---

## Handoffs in Agile

Handoffs are not explicitly an agile term, depending on what is meant by a handoff. Handoffs in this context are the process of handing over documented code from one developer or team to another. Handoffs can also mean handing off design to developers and a back and forth of finished products to review. In that context, handoffs can be inefficient. According to [Cann (2024)](https://medium.com/design-bootcamp/design-handoffs-dont-belong-in-agile-environments-61abba8e7848), “Agile is all about collaboration, adaptability, and delivering incremental value, yet many teams still rely on design handoffs — a legacy of the waterfall approach.” Handoffs often imply a break in flow that is commonly seen in traditional waterfall development approaches. 

---

## Continuous Integration and Delivery (CI/CD)

In agile, the focus is on continuous integration and delivery. According to [Red Hat (2025)](https://www.redhat.com/en/topics/devops/what-is-ci-cd), “Continuous integration (CI) refers to the practice of automatically and frequently integrating code changes into a shared source code repository. Continuous delivery and/or deployment (CD) is a 2 part process that refers to the integration, testing, and delivery of code changes.” This process allows for increased collaboration, less code conflicts, and less wasted time. 

---

## The Developer Experience

Developers often leave code at the end of the week, excited to have the weekend off and think “Yep! This is almost done, I'll just finish it Monday.” Only to come back on Monday and completely forget what they did on Friday. Or, even worse, you come back to the code months later for reference. By leaving good comments and properly named commits, as a developer you can have the ability to return to your code with no gaps in understanding. Instead of having to read through the code and try to remember what did what or what was remaining, you can simply reference your comments. 

---

## Why Documentation Matters

Handoffs are an issue for the developer with their own code, but imagine it was someone else’s. Not having good documentation of what the code does or what the project needs can leave other developers stranded. Whether it be for personal projects, school, or work, not having good handoffs leads to wasted time, misunderstandings, and more bugs down the line. 

---

## Personal Workflow in CIS-486

In my own code for CIS-486, I left commits often with the date included so that I could reference my notes with what we went over that day. I also left commits with messages regarding the topic, such as “updated readme.” These small bits of documentation help me to come back to my code and pick up where I left off. Additionally, creating issues in GitHub also helps keep track of remaining to-do items. 

---

## Example Code Snippet

Here’s an example of a comment I left in my Node app:

```javascript
// Create a MongoClient with a MongoClientOptions object to set the Stable API version
const client = new MongoClient(uri, {
  serverApi: {
    version: ServerApiVersion.v1,
    strict: true,
    deprecationErrors: true,
  }
});
```
---
## References

[Design handoffs don’t belong in agile environments (Cann, 2024)](https://medium.com/design-bootcamp/design-handoffs-dont-belong-in-agile-environments-61abba8e7848)

[What is CI/CD?: Pipeline Benefits and Tools (Queen, 2024)](https://www.crowdstrike.com/en-us/cybersecurity-101/cloud-security/continuous-integration-continuous-delivery-ci-cd/)

[What is CI/CD? (Red Hat, 2025)](https://www.redhat.com/en/topics/devops/what-is-ci-cd)