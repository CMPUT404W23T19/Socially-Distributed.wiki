Welcome to the Socially-Distributed wiki!

Members
=========================

| Name | CCID |
| :------------- |:-------------| 
| Haoyu Zhang | haoyu16 | 
| Qingya Ye | qye | 
| Smit Patel | smit |
| Marc-Andre-Haley | hmarcand |
| Reham | ablakoum | 

Project Scenario
=========================
1. I log into _SociallyDistributed_. I see my **stream** which is filled with **posts** that have arrived in my **inbox**. I browse them and I click **like** on anything by my **friend** Steph who is on another **node**.

2. When I click **like**, my node sends a like object to Steph’s inbox that **references** her post.

3. I then **comment** on Steph’s post. This sends a comment object to Steph’s inbox that references her post.

4. Steph’s node will process events at her inbox and **record** the comments and likes appropriately.

5. Then I write a **public post**, a **public service announcement** (**PSA**) about how public service announcements are pretentious performative social media and **you shouldn’t make them**. The irony is lost on me. I make an unlisted image post that contains an image for the PSA and reference it from my PSA post. Nonetheless my node records my post and makes a URL for both posts and then proceeds to send my public posts to the inboxes of everyone who **follows** me. My node knows who follows me and thus can just send the public post to each of those inboxes. Perhaps there will be a scaling problem in the future.

6. Later I write a **message** to Steph, a post that is **private** to just her. This post is sent to her inbox.

7. When Steph logs into her node she’ll see her stream and my public post will be on her stream. She should also see that I’ve liked and commented her post.

[User Stories](https://github.com/CMPUT404W23T19/Socially-Distributed/issues/5#issue-1577182337)
=========================

Project Deliverables
=========================
* **Part 0** - [sign up a repo](https://eclass.srv.ualberta.ca/mod/assign/view.php?id=6766828) 
* **Part 1** - [1/2 way implementation](https://eclass.srv.ualberta.ca/mod/assign/view.php?id=6766829):
    - For project part 1 you will demonstrate that your project implements at least 1/2 of the requirements outlined in [project requirement](https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/project.org). 
    - You will demonstrate this to the TAs in the lab. The demo should only be 10 minutes.
* **Part 2** - [Connect with Groups](https://eclass.srv.ualberta.ca/mod/assign/view.php?id=6766830):
    - For project part 2 you will finish enough requirements to interact with other systems. You will have to demonstrate connecting to at least 2 foreign systems.
    - **Deliverable**:
        - Screenshot of a foreign post on your web application.
        - URL to your publicly available API endpoint
        - Valid account credentials for using your application
        - Example CURL or HTTPIE command for authenticated get POSTS
        - `http --auth username:password GET https://somecmput404.herokuapp.com/api/author/{author_id}/posts/`
        - `curl -H "Authorization: Token sometokenhash" https://somecmput404.herokuapp.com/api/author/{author_id}/posts/`
        - URL to your web service API & documentation
The team(s) that you have coordinated with and their endpoints.
* **Part 3** - [Finish it off!](https://eclass.srv.ualberta.ca/mod/assign/view.php?id=6766831)