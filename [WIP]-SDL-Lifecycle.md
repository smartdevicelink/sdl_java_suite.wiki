## Overview
The SDL portion of your app should maintain a certain lifecycle that will help produce a great user experience. For this explanation we will be assuming the developer has chosen to use a specific service for their SDL Proxy management. 


![Basic Lifecycle](http://i.imgur.com/zpwuKTj.png)

## SDL Service
The service should only be running when there is a connection to a head unit that is SDL compatible. 

## SDL Router Service
While every app is required to have their own implementation of the SDL Router Service, only one of those implementations will be running at a time. This is to prevent every single SDL connected app from having to have their own service running when there is no connection established. 