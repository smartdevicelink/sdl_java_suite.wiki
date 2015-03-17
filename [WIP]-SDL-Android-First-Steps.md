# How to implement SDL into your app:
> This page is currently a work in progress and will be updated with better documentation as time goes on.

1. Clone the project from this repo. The latest stable commits will be in master and cutting edge stuff will be in the develop branch.
2. Import the project into your workspace.
3. Add the SDL Android Library as an Android library project to your project.
4. Add the SDL Router Service and SDL Broadcast Receiver as mentioned on the page "All About Multiplexing"
5. Create a new service that will house the SDL proxy object.
6. Implement the interface callbacks.