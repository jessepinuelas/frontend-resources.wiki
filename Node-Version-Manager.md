### Why do you need a Node version manager?
You don't, but it improves a developers experience significantly. Nvm affords several features to combat several short comings with the default installation. Below I have listed a few examples.  

#### Prerequisite  
[Install Git](https://git-scm.com/)  
   
1. Easily install any version of Node.js
2. Easily uninstall any version of Node.js previously installed
3. Installs in home directory which prevents having to sudo when installing npm packages
4. Isolated versioning (each version won't effect other versions dependencies)
5. Easily switch to any version `nvm use <version number>`
6. Set a default version (any global packages you install will default to this version) `nvm default <version number>`
7. [Zsh](https://github.com/robbyrussell/oh-my-zsh) and deeper shell integration

### Nvm Installation
1. Make sure your system has a c++ compiler. For OS X, [Xcode](https://itunes.apple.com/us/app/xcode/id497799835) will work, for Ubuntu, the build-essential and libssl-dev packages work.
2. Delete any previous version of NodeJS and it's dependencies
3. Open bash
4. `curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.32.1/install.sh | bash`
5. Verify your installation close and reopen your bash
6. `nvm --version`

###### Note: On OS X, if you get nvm: command not found after running the install script, your system may not have a .bash_profile file where the command is set up. Simply create one with touch ~/.bash_profile and run the install script again.
###### For additional details [visit NVM's Repo](https://github.com/creationix/nvm#install-script)

### Nvm Windows Installation  
1. Delete any previous version of NodeJS and it's dependencies (e.g. "C:\Users\<user>\AppData\Roaming\npm")  
2. The AppData directory located in C:\Users\yourAccount\AppData is hidden by default. To enable hidden files navigate to your (C:) select the organize dropdown > select view tab > under hidden files folders or drives select the show hidden files, folders and drives > click ok  
3. [Download installer](https://github.com/coreybutler/nvm-windows/releases/download/1.1.1/nvm-setup.zip) 
4. From the command line run the following `nvm install <versionNumber>` or `nvm install latest`  
5. Switch to version you installed `nvm use <versionNumber>`
6. For more details regarding NVMW [checkout nvmw repo](https://github.com/coreybutler/nvm-windows)  

