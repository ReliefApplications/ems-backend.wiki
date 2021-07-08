# Contribute

## 🗒️ Overview

Jira and Github can work together in order to better handle how JIRA tickets can be linked to Github issues.

Nevertheless, once connection is done, Github actions ( commits / pull requests / branches ) should use a specific syntax if we want a smart link between both applications.

## Tickets and issues

Tickets should only be created on Jira, in order to maintain consistency.

Link between Github and Jira can be done in Github, providing in the description ( or comments ) of branches / pull requests, the key of the Jira ticket when surround in brackets ( such as [JRA-34] ). Github will then create automatically the link with Jira ticket.

## Pull requests and branches

Once an issue is created on Jira, pull requests and branches can reference the associated ticket on Jira.

In order to do that, the name of branches / pull requests should start with the key of the Jira issue ( ex: `JRA-34` ).

This is important, when creating a branch, to refer the Jira ticket in the name, in order to link both.

More details there:

https://support.atlassian.com/jira-software-cloud/docs/reference-issues-in-your-development-work/

These different steps should be followed in order to work on a new ticket:

Start to create a new branch on your local machine:

```
git checkout dev
git pull
git checkout -b "<JIRA ID>_<name of branch>"
git push --set-upstream origin "<JIRA ID>_<name of branch>"
```

During development, you can commit as usual, the names of the commits should be automatic. 

⚠️ Try to push regularly, in order to avoid any lose of your code !

Working like that, the branch should automatically be linked to Jira ticket, and so, visible in Jira.

## Smart commits

Smart commits documentation is detailed there:

https://support.atlassian.com/jira-software-cloud/docs/process-issues-with-smart-commits/

In a nutshell, smart commits enable:

to comment issues / link them with Jira tickets

record time

move a ticket from a status to another one

⚠️ If the branch / pull requests is linked to an existing Jira ticket, the package.json configuration of both front-end and back-end projects should AUTOMATICALLY prefix the commit, to link it with the ticket. → you don’t have to put the ticket id in the commit, unless you want to link another issue.

⚠️ Be sure that the email of your git user is the same than the one of your Jira account.

## Writing principles 

All of these different features come with the commits a user can produce. Syntax of ALL commits should start with the key of referenced Jira issue ( ex: `JRA-34` )

### Comment

Adds a comment to Jira Software issue

Syntax: `<ignored text> <ISSUE_KEY> <ignored text> #comment <comment_string>`

Example: `JRA-34 #comment corrected indent issue`

### Time

Records time tracking information against an issue.

Syntax: `<ignored text> <ISSUE_KEY> <ignored text> #time <value>w <value>d <value>h <value>m <comment_string>`

Example: `JRA-34 #time 1w 2d 4h 30m Total work logged`

### Workflow transition

Transitions a Jira Software issue to a particular workflow state.

Syntax: `<ignored text> <ISSUE_KEY> <ignored text> #<transition_name> #comment <comment_string>`

Example: `JRA-090 #close #comment Fixed this today`