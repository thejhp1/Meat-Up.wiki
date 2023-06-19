# **Welcome to the APIproject wiki!**

**Was there something that you really struggled with and had to come up with a creative solution for?**
 - One thing during the project that I really struggled with was understanding how the project needed to be set up and how each table interacted with each other. A creative solution I came up with was instead of using the seeder data to test, I would create a new user and make new endpoints. This would verify everything was written correctly and not written to make the seeder data work.

**Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.**
 - The code logic that I am most proud of and used several times throughout the project was a flag check to see if a user was a part of the group with a status of 'co-host'. The flag would initially be set to false and then a loop would be run on the group's members to see if they have a status of 'co-host' and that the member's id matches the current user's id. If these conditions pass, the flag would be set to true which then would allow the user to continue the execution of the route. See image for details.

![Capture](https://github.com/thejhp1/APIproject/assets/124937654/f8f91610-87c7-4991-a54d-f113f4a9d018)

**Is there any section of code that you think is particularly clean/maintainable?**
 - I believe that this section of code is particularly clean and maintainable. It will be able to be reused in any custom express validator to make sure the 'start date' is not in the past and the 'end date' is after the start date. See image for details.

![Capture](https://github.com/thejhp1/APIproject/assets/124937654/52d22ea3-dd90-4611-b5f0-a68c270fc6ef)

**Was there anything you did to make the code DRYer?**
 - To make my code DRYer, I implemented a custom express validator to check whether certain values were correctly inputted. This allowed me to just reuse the custom express validator without having to write the checks the route each time. 

**What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?**
 - What I struggled with most during the project was understanding the database and how it interacts. When writing certain routes, I did not understand what the response was showing fully which led me to arrange the code in a way that was looking up the wrong information. This project taught me to read and understand the entire database before starting to write any code. 

**What did you learn about yourself as a solo programmer?**
 - Good: I learned that I am able to look up information on documentation if I am stuck on a certain issue. Also that I am able to manage time efficiently to finish the project on time and catch any errors should they occur.
 - Bad: I learned that I rushed into the project a little too quickly without understanding everything. Also that I lose track of console logs and don't remember to remove them after fixing a bug.

**Were there any tools that you used improve your workflow?**
 - The only tools that I used during the project were Postman, documentations and VSCode. Postman was able to improve workflow by allowing me to test endpoints a lot more quickly and efficiently instead of having to go through the console. 

**Is there something you would have done differently if you were to do it over again?**
 - Other than understanding the database fully first, there were a few checks that I could have written into a separate function. But I didn't realize how many times it would have been used.

**Is there something you would like to have done but didn't have the time to do? How would you have approached that feature or task?**
 - There were a few more checks for authentication and authorization that I would have liked to have done, but for times sake I did not do. I would have approached that feature by testing every way to make the program break and making sure there is a check for that.

**Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going?**
 - There was one moment when after doing code review and fixing all the issues that were given, an error occurred while testing an authorization portion of the routes. I was able to keep myself going by looking at how far I was already able to come with all the other routes.

**Is there something that you're excited about working on more in the future?**
 - Adding new features such as a way for all members of a group to communicate with each other in a chat section, is something that I am excited about working on more in the future.

**What did you learn about backend development?**
 - I learned that with backend development it is critical to understand your database structure and how it interacts. Also to test endpoints consistently during and after you finish making them because there can always be some unseen bugs as you're working on other routes.

**What parts of backend development are a good fit with your interests and goals? What parts are not?**
 - The parts of backend development that are a good fit with my interests is being able to work with and manipulate data. The parts that are not is working out the user authorization and authentication.

**If you were given a similar project to do now, do you think you could do it independently without an instructor? If not, how can you approach the next project with that in mind as one of your project completion goals?**
 - For the most part if a similar project was given to me, I can do it independently without an instructor, the only thing I would need someone for is to verify what the response is looking for. 

**What other features can you add to your project?**
 - Some other features that can be added to my project would be a chat/comment feature for members of a group or event. Also add some sort of data to keep track of which venues or events are doing best. 

**Is there any advice you could give to another developer looking to do the same thing as you?**
 - My advice to another developer looking to do the same thing as me would be to make sure that you constantly practice and refine your skills that you learn and to look up newer and more efficient ways to do things.