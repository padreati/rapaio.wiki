# Prerequisites

*Rapaio* library is written in Java. Since this is a continuous work in progress the best way to use the library is to have the source code and use it locally. Of course, this is not the only possibility. One can get published releases and use only the compiled artifacts. A list of published releases is [here](https://github.com/padreati/rapaio/releases).

One can commit code for a github project in two ways.
The first one is to clone a project you like and the second one is to commit directly into a project which either you own or collaborate on.

Either way you have to get a link from github to the project. In case of collaboration the direct link to rapaio project is [here](https://github.com/padreati/rapaio.git). For a cloned repository you would get a link like 'https://github.com/your_user_name/rapaio', where *your_user_name* is your used name (sic!).

# Install Intellij Idea

If you don't already have it, grab the *Community Edition* of IDEA from http://www.jetbrains.com/idea/download/. Extract the IntelliJ distribution somewhere convenient (e.g. under your home directory), and run `bin/idea.sh` to start the IDE.
You should then see a series of step-by-step configuration dialog boxes where you can enable or disable plugins. The less plugins you have activated, the more resource-efficient IDEA will be. The following steps will give you a minimal IDEA setup. You can always enable more plugins later if you need them.

* From the version control plugins you need only Git.
* From `Other plugins` you need GitHub and JUnit.

**Super tip:** In recent versions of Ubuntu, it is not straightforward in the default GUI to manually add application launcher icons. IDEA has a menu item to automatically create one at `Tools -> Create desktop entry`.

\subsection{Install JDK}

This library requires jdk 1.8 or newer. For testing the project needs junit. Other dependencies are not needed. The main reason is that the first of the only two principles which governs this library is ``Write yourself any feature you need, do not rely on external libraries''. As a consequence, you need only JDK at runtime, and for testing only junit. Any other thing is either a leverage of JDK (logging, image manipulation, graphics, etc) or written in library itself.

# Setup rapaio from GitHub

1. Create a directory which will hold `rapaio` modules and perhaps other modules. Suppose this directory is `/local/workspace/` (but you can name it how you like it).
2. IDEA allows you to check out Git repositories from GitHub in two ways. First case is when you have already open the IDE with a project and you want to setup a new one for `rapaio`. For this case you can use the menu `VCS -> Checkout from Version Control -> GitHub`. The other case is when you did not yet setup or opened a project yet. For the later case use the `Welcome to Intellij IDEA` dialog box, and action `Checkout from Version Control -> GitHub`.
2. In both cases the `Login to GitHub` dialog box will appear and you'll have to complete the fields for `Host:`, `Auth type: Password`, `Login` (often the email) and `Password`.
3. If you checked `Save password` than you are asked for a master password. With this password the IDE encrypts its own repository of passwords.
4. After successful log in, the `Clone repository` dialog box allows you to select a repository. The repository for `rapaio` project is https://github.com/padreati/rapaio.git. You have to select `Parent directory` to be something like `/local/workspace`, `Directory Name` as `rapaio` and push `Clone` button.
5. The IDE asks if you want to create a project from sources. In my setup I select `No` since I want `rapaio` as a module. After selecting `No`, you will be back in the `Welcome to Intellij IDEA` screen.
6. Now it's time to create the project. Select `Create new project`. In the `New project` modal dialog use `Empty Project` from the right panel and click `Next`, and from the new screen select as `Project location`: `/home/workspace` (or whatever you name it), and perhaps `Project Name: rapaio`, and push `Finish`.
7. IDE will create a new empty project for you (please remember that you already have the sources for rapaio) and open it. Because it's empty two things happens: it will show some warnings `Unregistered VCS root detected` which you should ignore it for now and it will show modal dialog `Project Structure` since the it is empty. In the `Project Structure` add a new module via `+ -> New module`. In the `New module` screen you will see a `Module SDK` option. It has to be JDK 8 or greater (if none exists, than selects `New -> JDK -> select JDK root -> OK`). Then action `Next` button. On the new modal dialog select a location for `Content root` to be `/local/workspaces/rapaio`, the other fields could remain the same, and click `Finish`.
8. Now it's time to solve `VCS root configuration problems`. For that you will have to click `Configure` link from notifications. In the modal dialog you have to solve 2 things: remove project from VCS (select it and click `-` button) and register `rapaio` under VCS (select `rapaio` module and click `+` button).
9. After all of this is done you can start to work. Final setups might need to change markings with right click and `Mark directory as` for src, tst or whatever. In order to experiment, you can create your own module, add `rapaio` as a dependency and work with data.

**Final notes:**

Please check if the sources for the project use JDK 8 or greater for language level. In case it is not properly set (compilation errors or similar), you would have to go to `Project Structure -> Modules -> rapaio -> Sources` and set the field `Language level` to `8 - Lambdas, types annotations, etc`.