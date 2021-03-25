A large portion of my 15 years tenure with Microsoft has been spent working with partners (ISVs, SIs and GSIs) and assisting them building their products and solutions on Microsoft Technologies and shipping them. Irrespective of my title and position, I acted in various roles such as a developer, App/Infra consultant, an architect and sometimes even wearing two hats of architect and program manager.

Now program manager is an interesting role. I never worked formally as a program manager. But I worked very closely with partners’ program managers and as I said earlier, sometimes acted as proxy in absence of such a position in the team. I have seen the transition from large scale enterprise application building using Waterfall model to more modern cloud-native applications using Agile methodology. Change is inevitable and hence the processes, methodologies and tools should change and adapt the new environment. Time to time people asked me this question - what is the best tool and methodology to be used by program management. This post is a humble effort to answer this tricky question. _Note: whatever written in this post is solely based on my point of view and personal experience._ I have added some links at the end of this post with good materials, videos, and books for reference.

Let’s take methodology first. After delivering a tremendous performance, our old fella “Waterfall model” is now retired. Let it enjoy its deckchair and beer. Let’s talk about younger and more vibrant Agile model. With Agile, you can split targeted product/solution features into smaller items or user stories and can work on them independently. There are many methodologies in Agile - Extreme Programming (XP), Lean Development, Crystal etc. But the two most popular are Scrum and Kanban. Let us concentrate on these two. So, which one is better? In my opinion both are equally efficient and potent. Your team’s choice should be based on the intent and fitment with the purpose you are trying to address. 

If time-bound sprints and cycles or stages of development suits you then Scrum is your buddy. On the other hand, if you like free flow of the user stories from development to deployment then Kanban is more suited for you. Both have their pros and cons and best way to choose between these two is to discuss both the methodologies with your team. Check which one is best fit for your type of work and CI/CD principles you prefer. The next question is which one of these 2 methodologies Microsoft Engineering teams use? The answer is both. It's based on the team’s discretion. 

When we talk about tools, it has no limits and bounds. I have seen people using Excel workbook efficiently and manage the lifecycle of the project as well as team constructs and product release etc. Project Management tools like MS Project and its new avatar Project Online is equally popular. But with the advent of cloud-native solutions and focus on streamlined CI/CD pipeline, DevOps tools that support automation, agile models, Dev, Test and Release management are gaining popularity. Some of the popular tools are Azure DevOps, Jenkins, Jira etc. Program Managers are also using these tools more frequently than typical Project Management tools.

A common myth or misconception about using specific DevOps tools for specific platform. In one such incidents I found a product team of one of our GSI partners is using Azure DevOps (at that time Visual Studio Online) for their .Net development and Jenkins for Java/Open-Source development. I asked them the why not a single product? They told us they felt VS Online will be more fit to .Net development as it’s a MS product and cannot be as effective for Open-Source development and vice versa. It took me few days and few sessions to break this block of mind. Being a Microsoft employee if you ask me my favourite DevOps tool, I’ll say Azure DevOps plus GitHub. But we never stop you if you are using Jenkins or any other such tools. In fact, if you attend DevOps OpenHack of Microsoft, you will be amazed as the instructors and proctors will ask you to use either Azure DevOps or Jenkins based on your choice. The next question is, what Microsoft Engineering teams use? The answer is predominantly Azure DevOps and GitHub as these are our in-house tools.

Here are some good resources, videos, and books for your referral:

Books:
[Agile Project Management with Kanban (Developer Best Practices): Amazon.co.uk: Brechner, Eric: 9780735698956: Books](https://www.amazon.co.uk/gp/product/0735698953/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)

[Agile Project Management with Scrum (Developer Best Practices): Amazon.co.uk: Ken Schwaber: 8601405033147: Books](https://www.amazon.co.uk/Agile-Project-Management-Microsoft-Professional/dp/073561993X/ref=tmm_pap_swatch_0?_encoding=UTF8&qid=1616703067&sr=1-3)

Videos:
[Azure DevOps - Learn about EPIC, Feature, Test Cases, Scrum Board, User Stories, Bugs/Defects etc. - YouTube](https://www.youtube.com/watch?v=QF9dEECBuQg)

[Agile Project Management with Kanban: Eric Brechner Presentation - YouTube](https://www.youtube.com/watch?v=CKWvmiY7f_g)

[Loving Azure Boards with GitHub repos - YouTube](https://www.youtube.com/watch?v=EhIsHg_cN-s)

Resources: 
[Azure DevOps Lab](https://www.azuredevopslabs.com/)

[GitHub Learning Lab](https://lab.github.com/)

[Scrum LifeCycle Simplified](https://github.com/pranabpaul-tech/agile/wiki/Scrum-LifeCycle-Simplified)
