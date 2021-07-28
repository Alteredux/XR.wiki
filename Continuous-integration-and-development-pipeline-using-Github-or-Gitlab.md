This wiki explains different ways to create a CI/CD pipeline using Github or Gitlab.

# Github
## Creating a CI/CD pipeline with Github Actions
Github has a built-in system that does the majority of the work for you (developers are lazy, it's well known).  

**Prerequisites:**
- Your application is hosted on a Github repository
- You have the admin permissions on the repo  

**Step 1: Click on the Actions tab**  
Go to your repository, then click the _Actions_ tab.
![image](uploads/f6e9fac601b70f99b293020e4cfd40ca/image.png)

**Step 2: Select a workflow for your pipeline**  
Github automatically detects your application's language and offers you several workflows you can add to your repository. Choose the one which suits you best.  
![image](uploads/dbd6fe1b80847e6c93a03df60bacfb4f/image.png)
This will create a yml file in the _.github/workflows_ directory.
![image](uploads/d7827ada99df3992cbe2ae5831691271/image.png)

**Step 3: Edit if necessary and commit changes**  
If you want to add, modify or remove a job, you can do it before pushing the changes, by clicking on the _Start commit_ button.  
![image](uploads/e4607238b812561c70e7cedffd3772a7/image.png)  
Your builds will be available under the _Actions_ tab.

<ins>Note</ins>: For more information, you can check the [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)

# Gitlab
## Creating a CI/CD pipeline with Auto DevOps (using Google Cloud Platform Console)  
Gitlab also has a built-in system to create a CI/CD pipeline, but it requires more setup. To do so, please follow the [Getting started with Auto DevOps](https://docs.gitlab.com/ee/topics/autodevops/quick_start_guide.html) documentation, which is more complete than what we could accomplish with the university's Gitlab.


# References  
- [Creating a CI/CD pipeline using Github Actions](https://medium.com/@michaelekpang/creating-a-ci-cd-pipeline-using-github-actions-b65bb248edfe)
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
- [Auto DevOps](https://docs.gitlab.com/ee/topics/autodevops/)
- [Getting Started with Auto DevOps](https://docs.gitlab.com/ee/topics/autodevops/quick_start_guide.html)