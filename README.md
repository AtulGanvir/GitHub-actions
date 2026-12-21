# GitHub-actions

## Topics

1. What is GitHub Actions
2. How to use - step-by-step DEMO
3. A demo workflow file - how to create, run, and check results
4. Terms: Workflows, Events, Jobs, Steps

## Features in GitHub to Create Custom Automated Workflows

## Stages in Development

- Automate SDLC workflows
- Implement CI/CD DevOps

```text
_______________________________________________________
|                                                     |
| Coding --> Build --> Deploy --> Testing --> Release |
|_____________________________________________________|
```

## DEMO

- **S1.** Sign up / log in to your GitHub account
- **S2.** Create a new repo (`GitHub-actions`)
- **S3.** In the repo, create a folder `.github/workflows` (you can create this using CLI/Git Bash or manually on GitHub)
- **S4.** In the `workflows` folder, create a YAML file with the `.yml` extension
- **S5.** Add the content of the workflow to the file
- **S6.** Commit and push the changes
- **S7.** Go to the repo main page and click on the **Actions** tab
- **S8.** Select the workflow from the left sidebar and check the logs and results

## Terms

- **WORKFLOW:** Collection of jobs, defined in a YAML file
  ```yaml
  name:
  ```
- **EVENTS:** Any activity in the repo that can trigger a workflow
  ```yaml
  on:
  ```
- **JOBS:** Collection of steps
  ```yaml
  jobs:
  ```
- **STEPS:** Actions to be taken (commands, scripts)
  ```yaml
  steps:
  ```

## Reference

- [GitHub Actions Reference Gist](https://gist.github.com/weibeld/f136048d0a82aacc063f42e684e3c494)


