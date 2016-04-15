This page describes how to set up the initial project with IntelliJ.

1) File -> New -> Project from Version Control -> GitHub
   Log in with your GitHub account

2) Import Project from external model -> Maven

3) Set checkmark at "Search for projects recursively", otherwise Intellij might not find your project in the next dialogue
   Click "Next" until you reach "Finish"

4) Now your project is set up, time to build it. Therefore, go to:
   View -> Tool Windows -> Maven Projects
   The Maven module should appear on the right side of your workspace
   Parent -> Lifecycle -> Rightclick on Package -> Run

5) You should find the jar here:
   webapp/de.developgroup.tec.rover.webapp/target/webapp-0.1.0-SNAPSHOT.jar