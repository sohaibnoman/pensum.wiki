### Trunk based development with TDD

At Leaf we practice our workflow with trunk based development. What is trunk based development? Mainly we have to types of development workflow, the feature branch workflow and trunk based development workflow. In the feature branch workflow each developer will make a separate branch to work on a certain feature. This can be long lived and with multiple people doing the same thing no one can se each others code in other words no one will know the true value of the code, before the start merging which could cause "Merge Hell", i.e many merge conflicts. This team would then use time to fix this conflicts before they can start developing again. Trunk based development focuses on pushing all the commit directly to the trunk i.e the mainline or master branch. With this practice can everyone know the current state of the code and there is only one single line of truth which is the mainline. Some conflict will occur, but those will be minor and could be resolved in hours. It's important that people commit and push their changes frequently to the mainline so that issues can be seen and resolved quickly. The main or master branch is always integrated and with automated testing it should always be ready for production.

What is TDD?

* clone repo
* branch
* write test
* run and fail test
* write code and pass test
* refactor (modify, change code to be more readable effective)
* make a pull request
* wait for approval, pull main and repeat

### How to check code quality

One important question

### Not finished features in mainline

### Continuous Integration vs Continuous Delivery vs Continuous Deployment

......

Work in tiny steps and integrate at least daily

TDD: https://www.youtube.com/watch?v=llaUBH5oayw
CI/Trunk based development: https://trunkbaseddevelopment.com/branch-for-release/

https://www.youtube.com/watch?v=ykZbBD-CmP8

https://guides.github.com/introduction/flow/


