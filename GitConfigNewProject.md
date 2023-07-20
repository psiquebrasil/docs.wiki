# Configuring new repository

This wiki aims to provide basic guidelines for **setting up** a new repository.

Go to the project's settings tab and apply the settings below:<br>
![Settings](https://github.com/psiquebrasil/docs/blob/main/assets/settings.png)<br>

1. **Configuring the repository**<br>
* In the **PULL REQUESTS** section check the automatic deletion of branches, to avoid unnecessary branch pollution.<br>
![Auto delete](https://github.com/psiquebrasil/docs/blob/main/assets/auto_delete.png)

2. **Configuring the branches**
* In the **Branches** session at the top of the default branch, set development to main, so that whenever someone clones the project, the **development** branch is already set.<br>
![Switch branch](https://github.com/psiquebrasil/docs/blob/main/assets/switch_branch.png)<br>
* After selected, click on **update** and confirm the dialog message.<br>
![Select development branch](https://github.com/psiquebrasil/docs/blob/main/assets/development_branch.png)<br>
* In the **branches** menu add a protection rule by clicking on **Add branch protection rule**<br>
![Add branch rule](https://github.com/psiquebrasil/docs/blob/main/assets/add_branch_rule.png)
* Define the **Branch pattern name** with the following directive `[dmmr][eaae][visl]*` which should cover the essential branches: master,development, release, main.<br>
![Branch name patter](https://github.com/psiquebrasil/docs/blob/main/assets/branch_name_pattern.png)<br>
* Check the **Require pull request...** option and the first child option to ensure that the entire code is reviewed before entering the branches of the defined pattern<br>
![Require PR](https://github.com/psiquebrasil/docs/blob/main/assets/require_pr.png)<br>
* Finally, check the **Require status checks...** option and all child options, which aims to ensure that the automated routines are executed<br>
![Require status checks](https://github.com/psiquebrasil/docs/blob/main/assets/require_status_checks.png)