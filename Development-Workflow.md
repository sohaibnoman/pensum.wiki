### Trunk based development with TDD

At Leaf we practice our workflow with trunk based development. What is trunk based development? Mainly we have to types of development workflow, the feature branch workflow and trunk based development workflow. In the feature branch workflow each developer will make a separate branch to work on a certain feature. This can be long lived and with multiple people doing the same thing no one can se each others code in other words no one will know the true value of the code, before the start merging which could cause "Merge Hell", i.e many merge conflicts. This team would then use time to fix this conflicts before they can start developing again. 

![04 Hotfix branches-svg](https://user-images.githubusercontent.com/42720743/125070122-f8a2fc00-e0b7-11eb-95b3-1fb7c7b17137.png)

Trunk based development focuses on pushing all the commit directly to the trunk i.e the mainline or master branch. With this practice can everyone know the current state of the code and there is only one single line of truth which is the mainline. Some conflict will occur, but those will be minor and could be resolved in hours. It's important that people commit and push their changes frequently to the mainline so that issues can be seen and resolved quickly. The main or master branch is always integrated and with automated testing it should always be ready for production. We can then tag a certain version and deploy it, when an error occurs in deployment, branch out a release branch from that tag, fix the bug in MAIN branch then cherry pick it to the release branch and tag an update. Illustration given below.

![03 Mary's Repository-svg](https://user-images.githubusercontent.com/42720743/125070834-c8a82880-e0b8-11eb-9c80-3aeadde86de5.png)

What is TDD? TDD is based on testing first principles i.g you write a test for a feature you want to add, se the test fail then write the code to make it pass, then refactor. By test driven development you can always confirm that your test works an intended. A simple workflow is given below.

<img src="https://user-images.githubusercontent.com/42720743/125071265-5ab03100-e0b9-11eb-9349-0ef01c36f23a.png" width="300" />

* clone repo
* branch
* write test
* run and fail test
* write code and pass test
* refactor (modify, change code to be more readable effective)
* make a pull request
* wait for approval, pull main and repeat

### How to check code quality

One important question is how code quality can be checked when every one commits to the main branch. There two main ways we can practice Trunk based development, first we commit directly to the main branch this is usually done in small groups of developer. To compensate for the direct commits, we can practice pair programming where the review is being done ad the code is written and no Pull Requests is needed, the new programmers will then get a better guide into the code and coding practice, but fewer reviewers will get the chance to look at the changes being made. The other way is to use something called short lived feature branches, here the developer need to split his work into batches and for each batch he commits and makes a pull request. There reviewers can review the code and merge the changes into he main branch, some hiccups if the review period takes time, the developer will by held back so it should be done fast, and developers should make small batches and ideally commit multiple times a day, if the commit takes long time some benefits of trunk based development might be lost. Main tule: Work in tiny steps and integrate at least daily

![07-svg](https://user-images.githubusercontent.com/42720743/125070851-ce057300-e0b8-11eb-916d-0da3158d41b7.png)

### Continuous Integration vs Continuous Delivery vs Continuous Deployment

Continuous Integration (CI) is that the code and all part of it is always integrated, this can be achieved with trunk based development and GitHub. If the source code is managed at GitHub and we always commit to the main branch the different features will almost always be integrated and in cases they are not, we can and should fix that early.

Continuous Deployment (CD) has an extra step the code cant only be done and integration ready, it also need to pass automated test and be ready with confident for deployment and be deployed on the go.

Continuous Delivery (CD) on the other Hans also required test focused and rest for deployment code, but unlike Continuous Deployment don't require it to be deployed, it need to be ready for deployment all the time, but we can choose not to deploy it for business reasons.

At Leaf we practice CI/CD with the code always being integrated and ready for deployment, but we only deploy when ww se fit for updates. The integration step is covered by trunk based development and GitHub, while the Continuous Delivery part is taken care of by Github actions which run automated test and build the code, deployment is covered with CodeMagic, where we watch v* pattern tags and then deploy to the App stores.

### Not finished features in mainline

If a feature is not finished how can it be pushed into the production code in the main branch? The way to go around the hurdle is to use something called branch by abstraction. If some code is not done, most developers will be hesitant pushing it into the main branch. With branch by abstraction this can be done without messing up the production code, for simple usage the feature being worked on can be commented out, have a switch for tun on and off or just not be connected to the application while its not done, this way it can be pushed to the main branch and not break the application as well as other developers can see the changes being made and adapt their code to them.

### Resources 

Main:
* TDD: https://www.youtube.com/watch?v=llaUBH5oayw
* CI/Trunk based development: https://trunkbaseddevelopment.com/branch-for-release/
* Trunk based development in VSCODE: https://www.youtube.com/watch?v=ykZbBD-CmP8
* Github: https://guides.github.com/introduction/flow/
* CI/CD: https://www.youtube.com/watch?v=aoMfbgF2D_4&list=LL&index=42
* Git workflows BitBucket: https://www.atlassian.com/git/tutorials/comparing-workflows#centralized-workflow

Additional:
* https://www.youtube.com/watch?v=ZnVMsZX3WU0
* Google Trunk Based Development: https://cloud.google.com/architecture/devops/devops-tech-trunk-based-development
* Atlassian: https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development
* Google CI: https://cloud.google.com/architecture/devops/devops-tech-continuous-integration



