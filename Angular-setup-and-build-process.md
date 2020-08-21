## 1. Set up Node.js and Angular CLI.
1. Visit [Setting up the local environment and workspace](https://angular.io/guide/setup-local) at angular.io
2. Perform actions described in [prerequisites](https://angular.io/guide/setup-local#prerequisites)
3. Perform [Step 1: Install the Angular CLI](https://angular.io/guide/setup-local#step-1-install-the-angular-cli) of manual

*Please note that you might require administrator rights to perform the installation of Angular CLI. You might need to run the commands with _sudo_ in Linux or Mac OS*

## 2. Make sure you have Python3 installed
1. Run following command in your command line  
   > $ python3 --version  
   Python 3.8.2

or on Windows
   > $ python --version  
   Python 3.8.2
2. Install Python if needed by following instructions on [Python.org](https://www.python.org/downloads/)

## 3. Prepare the working environment
1. Checkout ***test-site*** project from https://github.com/jdi-testing/test-site
2. Checkout ***jdi-light*** from https://github.com/jdi-testing/jdi-light  
   _It is important that checked out test-site and jdi-light folders are placed into same folder_
3. Set working branch of ***jdi-light*** to ***gh-pages***

## 4. Make changes to test-site and propagate them to jdi-light
1. Perform whatever changes you need (e.g. add ***id***s to some elements)
2. Run build_to_jdi-light.sh script from ***jdi-light*** folder
   >$ sh build_to_jdi-light.sh 
3. Follow the instructions

The script would perform a test build and display it in your browser.  
Once you return back to terminal, you will be prompted to either proceed with the changes or terminate the job.  
Proceeding would build the js files and place them to jdi-light/angular folder which can then be used by jdi-light project.