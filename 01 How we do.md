Wutson is a series-tracker for TV, a guide to what's on (do you get it? Do you?). It's similar to SeriesGuide or SeriesAddict, in that you should be able to track the shows that you're watching (and which episodes you've seen).

I wanted to describe how we build apps at Novoda, using an app I wrote as an example. This would include all stages of the project, even how we use tools like GitHub, Basecamp and JIRA to keep everyone involved and invested throughout the project.

I chose to work on Wutson because I wasn't fond of any of the existing series trackers ("it's not you... it's me"). It should be quite a visual app so it can highlight the design stages, and also serve as a testbed for an increasing interest I have in accessibility in Android apps.

This is how we do.

# Tools

This year, Paul and Xavi have been delivering their Software Craftsmanship talk, [Y U No CRAFTSMAN](https://speakerdeck.com/xrigau/y-u-no-craftsman), describing how we work at Novoda, and how we try to encompass the [principles of software craftsmanship](http://manifesto.softwarecraftsmanship.org) in our day-to-day work. But where would a craftsperson be without their set of tools?

What we'll need for this project (subject to change, because... err... agile!):

- JIRA
- BaseCamp, Google Drive
- GitHub, Jenkins
- Android Studio, Genymotion

## JIRA
_alternatives: Pivotal Tracker, Trello, RedMine_

We use JIRA to organise our time - it provides visibility to all the tasks that we have indicated that we _want_ to achieve in the current sprint and the current status of each of those tasks.

We only add a task (/bug/story) to a sprint when all the dependencies for that task have been met - we shouldn't start a sprint with tasks that cannot be completed because another task needs to be completed first.

For example, if there is task to _"Update the buttons on Screen X to match the design"_ then before this task can be added to the sprint:

- the design mockup
- the design spec (paddings, colors, typefaces)
- all required assets (9 patches in all the relevant densities)

should be available as attachments to the task _in_ JIRA; a random developer should be able to jump onto the project and have all the things needed to complete the task, without having to hunt things down in various places/chase up designers for missing assets.

JIRA is used not only as a tool to help us organise our time - it's used to track our progress and promotes accountability (both of the development team and the product owner).

It's important to remember you are a team (never clients vs. development). With this in mind, create tasks with clear and unambiguous acceptance criteria. If during a sprint review, the acceptance criteria is met, but the product owner isn't happy, we still mark the task as complete, and create a new one. What time is it? EXAMPLE TIME!

> In order to be assured my data is up to date, as Finn, I want manually refresh my data
>
> Given I am on the data screen,  
> When I press the "Fetch data" button,  
> The app should present the most up-to-date data

<img src="acceptance_criteria_poor.gif" alt="App implementing acceptance criteria as-is" width="360px" />

PO: "Hmm, this is a bit jarring. You click the button, nothing happens, then BOOM new data? Why is there no loading indicator? We can't ship this."

You: "The current implementation matches the existing acceptance criteria so this story should be accepted as complete. You're right though, this is jarring - let's add a new story, with acceptance criteria that covers the missing aspects."

> In order to be assured my data is up to date, as Finn, I want to see feedback when I refresh my data manually
>
> Given I am on the data the data screen,  
> When I trigger a manual refresh,  
> The app should display a loading indicator that disappears when the data loads

<img src="acceptance_criteria_better.gif" alt="App implementing new, more specific acceptance criteria" width="360px" />

PO: nice.

Wutson will have a private JIRA board (though I may switch to a public Pivotal Tracker/Trello after a while).

# Basecamp, Google Drive
_alternatives to Basecamp: Freedcamp_  
_alternatives to Google Drive: Dropbox, SugarSync, Box.com_

We attach final assets to JIRA tickets so that developers have what they need to implement a feature. What about discussion and iteration, and WIP/original PSDs and stuff?

At Novoda, we use Basecamp for discussion. Often, our designers will show designs here for discussion with the client. This can include anything from sketches to mock ups, but the point is that the discussion is open and focused (want to talk about something else? Start a new thread). Once a design has been okayed, the final assets will be added to the relevant JIRA tickets.

PSDs, AI and other original files will be handled by the design team. We've got a shared Google Drive (for the project) but the design team (as of writing) also use Dropbox internally because it handles syncing of large files a lot quicker than Drive right now.

Wutson won't use Basecamp nor Google Drive as I'll be working on my own.

# GitHub, Jenkins
_alternatives to GitHub: BitBucket, Beanstalk_  
_alternatives to Jenkins: Travis CI, AnthillPro, Greenhouse CI_

All our projects are version controlled using git and we've grown our process to accommodate some of the features available in GitHub, namely Pull Requests (code review) and GitHub wiki.

Anything that hits our main branch (master/develop) has gone through the pull request process. We've also setup Jenkins, a continuous integration server, to trigger a build whenever something has been merged into the main branch.

Wutson will be developed on a [public repo using GitHub](http://www.github.com/ataulm/Wutson) but won't be using a PR process. I've set my default branch to be `dev` and I'll be working on feature branches, and merging back into `dev`. Commits at which releases are made will be merged into `master`.

Wutson won't use a CI.

# Android Studio, Genymotion
_alternatives to Android Studio: IntelliJ IDEA, Eclipse_  
_alternatives to Genymotion: Intel-powered Android emulator, real devices_

We've been using Android Studio since it was released at Novoda. It's approaching a 1.0 release and we consider it stable enough for development.

On client projects, we've generally stuck to the stable versions, and only the team lead can give the OK to update so as not to waste time with broken tools.

Given Wutson isn't being developed for a paying client, I'll be running the canary build, and all the latest build tools.

Since Genymotion v2, I can't develop on Android without it. It starts quickly, and I can deploy relatively quickly. The downside is that you need to buy the pro version for screen recording capabilities (we always add screenshots/gifs to pull requests when the UI changes) but I'm happy to switch to a real device when I need to.

# Other tools
- A physical whiteboard and dry-erase markers to plan things out/draw diagrams
- Google Keep (or a whiteboard) for the day's TODO list
- I find SourceTree is invaluable for breaking up changes into small chunks when you've gone too far between commits. On Linux, I used Gitg.

I'll document the process throughout work on Wutson, to better explain how I use the tools listed above and to help describe the (ever-changing) process at Novoda. Stay tuned!
