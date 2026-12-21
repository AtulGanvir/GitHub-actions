# GitHub-actions
===============================

Topics
-1. What is Github Actions
-2. How to use - step by step DEMO 
-3. A demo Workflow file - how to create, run and check results
-4. terms : Workflows, events, jobs, steps

##Features in GitHub to create custom Automated Workflows

##STAGES IN DEVELOPMENT

- automate SDCL workflows
- implement CI CD DevOps

______________________________________________________
|                                                     |
| Coding --> Build --> Deploy --> Testing --> Release |
|                                                     |
______________________________________________________

##DEMO

- S1. Sign-up / Login to GitHub Acc
- S2. Creating a new repo (GitHub-actions) 
- S3. In the repo create a folder .guthub/workflows 
        you can create this using CLI (gitBash) or manully from Github
- S4. In the workflow folder creat YAML file with .yml extention 
- S5. Add the content of the workflow in the file 
- S6. Commit and push the changes
- S7. Go to repo main page and click on 'Actions' tab
- S8. Select the workflow from the left side bar and check the logs and results

##terms
    WORKFLOW : collection of jobs, defined in a YAML FILE
    name:

    EVENTS : any activity in the repo That can Trigger a workflow
    on:

    JOBS : collection of steps 
    steps:

    STEPS : actions to be taken commands scripts
    steps:


ref - https://gist.github.com/weibeld/f136048d0a82aacc063f42e684e3c494


