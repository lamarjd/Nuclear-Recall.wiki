Welcome to the Don't-Forget-The-Milk wiki!

# DB SCHEMA
![image](https://user-images.githubusercontent.com/98356168/200944795-ab157428-83ba-4ba1-af8c-369dab9a9407.png)


# Useful links
* [Live site](https://nuclear-recall.onrender.com/)
* [Trello board](https://trello.com/b/bBuxjXGN/dont-forget-the-milk)
* [github repo](https://github.com)
* [Figma design](https://www.figma.com/file/FYtPXUDZwTOwUi9WQqmhpn/Milk?node-id=0%3A1)
* [Burn-down list notes](https://docs.google.com/document/d/1yT5tGWx1Zom6dTdVCwyHrkhucAtR6a-cQk6xc8_5KiI/edit)
* [Scorecard](https://docs.google.com/spreadsheets/d/1Mme9FICYm8-np6uyO4AM5U6aXSuTEPuZh6sMCuF47ug/edit#gid=1641470334)


# User Stories
## Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Tasks
     
* As an authorized user, in `/tasks`,  I can create a task and the task will be loaded onto the screen where I can view it with no major issues.  After creation, I can set a due date for the task with the Due Date not being required, but simply optional. The layout of the site will be easy for me, a person who struggles with technology, to navigate.  This will assist me in carrying out any projects or goals in my personal or business life. I can easily list out the tasks that I need to carry out.  In the `/tasks/:id` I can update or delete the tasks as needed.  After I mark the task as complete the task will disappear from my uncompleted task section and appear in a completed task section. This completed section can be viewed in `/tasks/complete`     

## Lists

* As an authorized user I can create groups of tasks (called lists) at will (lists being optional for each task) in `/lists`.  Similar to before this will be easy for myself, a person who struggles with organization, to achieve.  In addition, despite this second layer of complexity myself, who is not 
comfortable with computers, will feel at ease.  I can add an already created task to my new list via `/lists/:id`. I will also be able to update the name of list and delete a list via the same endpoint the tasks in the list, and notes, will also be deleted).

## Search

* As an authorized user I can search all tasks and lists using certain letters, words, or combination of words, letters, or any characters such as 
 numbers via `/search/params.`  The params in the endpoint depending on the search being carried out. The grouping of tasks will change based on the search results in an easy to read manner.  The search arguments, in the search bar, will persist after the search is made, and I can update the character input as needed to modify, or fine tune the search.  This will, naturally, change the params in the endpoint.  After I am done with the search I can hit a reset button and all the original tasks will reappear onto the screen.  

## Notes

* As the original author of my task I will be able to write notes about the task at will via the `/tasks/:id` url endpoint.  These notes will appear in an intuitive area of the screen called the task details window.  I will be able to edit (update) any notes on any task that I have created via `/tasks/:id/notes/:noteId`.  The layout of the notes will be in such a manner that myself, a person who struggles with organization and technology, will not feel overwhelmed.  I will be able to delete any note that I have created.  



# Getting Started

1. Add onboard/setup notes

# The Design/Development Cycle

First off, this is an ever-evolving process. It's possible some of this may be out of date. If you notice that this is the case, please update it!

Work is always scoped out in Trello in the form of stories, which move along [The Main Board](https://trello.com/b/bBuxjXGN/dont-forget-the-milk) as they mature into deployments. This board comes with a few hard-and-fast rules designed to reduce insanity.

## The Trello Board
1. Feel free to create a story if you perceive a need for something. Stories always begin in the **Brainstorming** list. Once a story has a clear **Definition of Done**, feel free to move it to the **Backlog** list. It's probably a good idea to talk through your story with someone else.
1. If it's your story, it's your responsibility to keep it in the correct list! Code reviewers may move stories out of **Code Review** as needed. As a code reviewer, be sure to check that your reviewee knows he's had a review.
1. Stories can _only_ be moved to the "Delivered QX 2022" list after conversing with Rick. This rule exists to ensure that there are no weird repo states for the next story.

## When it's ok to merge straight into master

**NOTE: DO NOT FORCE PUSH INTO MASTER VIA `git push master --force` WITHOUT TALKING IT THROUGH! 99/100 times, this is the wrong solution, and will piss off anyone else with a downstream branch. It's also a pain in the ass to fix. Just don't.**

Generally, code authors are encouraged to use a github PR with a code review in order to get code merged into `master`. That said, sometimes self-merging a PR can be warranted. For that to be the case, the following should be true:

1. `master` is currently broken.
1. The fact that `master` is broken is blocking work from getting done.
   * Alternatively, public users are unable to use the app.
1. You're not comfortable working off a sub-branch (i.e. `broken-master` -> `fixed-master` -> `123-working-branch`) that can be rebased later.
1. You've created a PR, reached out for a code review via discord, waited a reasonable period of time, and haven't gotten a response.

In short, if the house is on fire and no one else is around, put out the goddamned fire. If instead of a fire, it's a broken kitchen window, relax and carefully pick up the glass.

## How to get a code review

Once you pick up a story, you'll want to create a new branch for that story. Branches are named by looking at _the story id number_. This can be found by clicking on the story, and finding the number in the url, like so:

<img width="711" alt="trello-story-number" src="https://user-images.githubusercontent.com/4432541/179653842-ec65e049-4673-4a65-9beb-8500f91c2974.png">

In this case, this is story #1, and the story's name is **Blah blah**, so the branch should be named `1-blah-blah`. If you needed to break a story into multiple PR's, you might name them something like:
   * `1-blah-blah-first-part`
   * `1-blah-blah-database-migration`
   * `1-blah-blah-interface` 
   * etc

A very clean way to create a branch is via the following process:
   1. `git checkout master` -- sets your current branch to `master`.
   1. `git pull --rebase origin master` -- updates your local copy of master to be mergeable into the version on github,
   1. `git checkout -b your-branch-name-here` -- creates a new branch that can be later merged into origin/master (the github version).

The second command with `--rebase` is important, because other developers may have merged code into `origin/master`, leaving your local `master` branch behind the times. This is ok, it happens all the time. What you want to avoid is to miss the `--rebase` step before creating a new branch. Reason being, you'll have to rebase eventually, and if someone else has modified the same file(s) as you have, a late rebase can get ugly. So, skip the ugliness, and rebase before creating a new branch!

So then you do your development, get the code to a good spot, then push the branch up to github via:
   * `git push --set-upstream origin your-branch-name-goes-here`

It's probably a good idea to do this early and often, in case you accidentally lose a local copy. Once you run the above `--set-upstream` command, all you have to do for subsequent pushes is:
   * `git push`

Next, create a new PR [here](https://github.com). Choose the branch that you just pushed up. Generally, you'll merge into the `master` branch.

Once you create the PR, go through and annotate the crap out of it. Explain any odd bits of code. Explain where you were unsure about things. Note anything you'd like the reviewer to pay special attention to.

Finally, pick one or more reviewers through the GUI. Now for the hard part: you need to attract the attention of those people. Github notifications are notorious for being quiet. Discord is louder. If you need something immediately, SMS works. Be creative!

## The code review process

1. Read the annotations, read the code, and communicate! See the following sections for ideas on what to look for.
1. Leave a comment in the story's Trello card.
1. Try and over-communicate the fact that the code review is done. @mention the author on discord.
1. If the code is ready to be merged, feel free to move the card into the *Ready to merge* column on Trello.

## The Ideal PR

These are guidelines to make life easier for both the coder, the reviewer, and others who might be working on the same code in parallel. These aren't hard-and-fast rules. The more you stick to them, the easier life will be for everyone.

So, what's the ideal PR look like?
1. Addresses exactly one story, or one fraction of a story.
1. Fewer than 300 lines of code.
1. The PR description links back to the Trello story.
1. The PR description explains, at a high level, what the code does.
1. The PR description explains to the reviewer any steps needed to QA the code.
1. The PR body is annotated by the author of the code, to give the reviewer an idea of where the cruxes are, to ask questions about things that may have been unclear, or to call out cool things that the author is proud of.
1. All new code has test coverage.
1. All tests pass.

So, about that 300 line limit. There was a study done awhile back (I can't find it) showing an inverse correlation between PR size and the number of suggestions left by code reviewers. The longer the PR, the fewer suggestions there were per line of code. In other words, reviewers don't want to hassle with going back and forth with the author over smaller suggestions; they just want to get the monster PR merged in. By focusing on putting together a smaller PR, there are a number of benefits for both the author and the reviewer:
1. The author gets more feedback, especially on smaller things like code style, naming, and principles.
1. The author is forced to focus on being surgical, which leads to smaller changes that are less likely to break things.
1. The reviewer can wrap his head around the work being done, and in doing so, catch more bugs and potential problems.
1. The story writer is forced to build small stories that can be generally be completed in a shorter time window.
1. The project manager has a better sense of how long things are going to take.

## The less-than-ideal PR

Knowing what a good PR looks like, let's look at some qualities of an ugly PR:
1. Long, thousands of lines of code.
1. Not much description in the PR summary
1. Little to no annotation in the code review.
1. Crosses multiple stories.
1. Does far more than the absolute minimum needed to complete a story.
1. Missing test coverage.
1. Failing tests, especially old tests that were passing before the PR started.

Sometimes, the above is unavoidable. When your PR starts to resemble this description, reach out to someone and discuss your options. It could save you and the reviewer a ton of time and headache to have that conversation.
