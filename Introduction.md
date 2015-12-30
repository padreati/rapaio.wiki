# Introduction

## Why another library for statistics and machine learning?

There are a lot of software stacks out there which provides a lot of nicely crafted tools for statistics, machine learning, data mining, pattern recognition, and anything else you might think of. Many of the are available as open source, their quality is high and they are full of reach features. 

**TODO:**

## Prerequisites

*Rapaio* library is written in Java. Since this is a continuous work in progress the best way to use the library is to have the source code and use it locally. Of course, this is not the only possibility. One can get published releases and use only the compiled artifacts. A list of published releases is [here](https://github.com/padreati/rapaio/releases).

One can commit code for a github project in two ways.
The first one is to clone a project you like and the second one is to commit directly into a project which either you own or collaborate on.

Either way you have to get a link from github to the project. In case of collaboration the direct link to rapaio project is [here](https://github.com/padreati/rapaio.git). For a cloned repository you would get a link like 'https://github.com/your_user_name/rapaio', where *your_user_name* is your used name (sic!).

## Install Intellij Idea

If you don't already have it, grab the *Community Edition* of IDEA from http://www.jetbrains.com/idea/download/. Extract the IntelliJ distribution somewhere convenient (e.g. under your home directory), and run \texttt{bin/idea.sh} to start the IDE.
You should then see a series of step-by-step configuration dialog boxes where you can enable or disable plugins. The less plugins you have activated, the more resource-efficient IDEA will be. The following steps will give you a minimal IDEA setup. You can always enable more plugins later if you need them.

\begin{enumerate}
	\item From the version control plugins you need only Git.
	\item From ``Other plugins'' you need GitHub and JUnit.
\end{enumerate}

\textbf{Super tip:} In recent versions of Ubuntu, it is not straightforward in the default GUI to manually add application launcher icons. IDEA has a menu item to automatically create one at ``Tools -> Create desktop entry''.

\subsection{Install JDK}

This library requires jdk 1.8 or newer. For testing the project needs junit. Other dependencies are not needed. The main reason is that the first of the only two principles which governs this library is ``Write yourself any feature you need, do not rely on external libraries''. As a consequence, you need only JDK at runtime, and for testing only junit. Any other thing is either a leverage of JDK (logging, image manipulation, graphics, etc) or written in library itself.


\section{Setup rapaio from GitHub}

\begin{enumerate}
	\item Create a directory which will hold \texttt{rapaio} modules and perhaps other modules. Suppose this directory is \texttt{/local/workspace/} (but you can name it how you like it).
	
	\item IDEA allows you to check out Git repositories from GitHub in two ways. First case is when you have already open the IDE with a project and you want to setup a new one for \texttt{rapaio}. For this case you can use the menu \texttt{VCS} -> \texttt{Checkout from Version Control} -> \texttt{GitHub}. The other case is when you did not yet setup or opened a project yet. For the later case use the \texttt{Welcome to Intellij IDEA} dialog box, and action \texttt{Checkout from Version Control} -> \texttt{GitHub}.
	
	\item In both cases the \texttt{Login to GitHub} dialog box will appear and you'll have to complete the fields for \texttt{Host:}, \texttt{Auth type: Password}, \texttt{Login} (often the email) and \texttt{Password} (often the password for github).
	
	\item If you checked \texttt{Save password} than you are asked for a master password. With this password the IDE encrypts its own repository of passwords.
	
	\item After successful log in, the \texttt{Clone repository} dialog box allows you to select a repository. The repository for \texttt{rapaio} project is \url{https://github.com/padreati/rapaio.git}. You have to select \texttt{Parent directory} to be something like \texttt{/local/workspace}, \texttt{Directory Name} as \texttt{rapaio} and push \texttt{Clone} button.
	
	\item The IDE asks if you want to create a project from sources. In my setup I select \texttt{No} since I want \texttt{rapaio} as a module. After selecting \texttt{No}, you will be back in the \texttt{Welcome to Intellij IDEA} screen.
	
	\item Now it's time to create the project. Select \texttt{Create new project}. In the \texttt{New project} modal dialog use \texttt{Empty Project} from the right panel and click \texttt{Next}, and from the new screen select as \texttt{Project location}: \texttt{/home/workspace} (or whatever you name it), and perhaps \texttt{Project Name: rapaio}, and push \texttt{Finish}.
	
	\item IDE will create a new empty project for you (please remember that you already have the sources for rapaio) and open it. Because it's empty two things happens: it will show some warnings \texttt{Unregistered VCS root detected} which you should ignore it for now and it will show modal dialog \texttt{Project Structure} since the it is empty. In the \texttt{Project Structure} add a new module via \texttt{+} -> \texttt{New module}. In the \texttt{New module} screen you will see a \texttt{Module SDK} option. It has to be JDK 8 or greater (if none exists, than selects \texttt{New} -> \texttt{JDK} -> select JDK root -> \texttt{OK}). Then action \texttt{Next} button. On the new modal dialog select a location for \texttt{Content root} to be \texttt{/local/workspaces/rapaio}, the other fields could remain the same, and click \texttt{Finish}.
	
	\item Now it's time to solve \texttt{VCS root configuration problems}. For that you will have to click \texttt{Configure} link from notifications. In the modal dialog you have to solve 2 things: remove project from VCS (select it and click \texttt{-} button) and register \texttt{rapaio} under VCS (select \texttt{rapaio} module and click \texttt{+} button).
	
	\item After all of this is done you can start to work. Final setups might need to change markings with right click and \texttt{Mark directory as} for src, tst or whatever. In order to experiment, you can create your own module, add \texttt{rapaio} as a dependency and work with data.
	
\end{enumerate}

\framebox[1.2\width][l]{\textbf{Final notes:}}

	Please check if the sources for the project use JDK 8 or greater for language level.
	In case it is not properly set (compilation errors or similar), you would have to go to
	\texttt{Project Structure} -> \texttt{Modules} -> \texttt{rapaio} -> \texttt{Sources} and set the field \texttt{Language level} to \texttt{8 - Lambdas, types annotations, etc}.	
