# Prerequisites
1. You have a local copy of the repository.
2. [Node.js and npm](https://nodejs.org/en/) are installed on your machine.

# Setup
1. cd to src/main/webapp and run <code>npm install</code>. This will fetch and install the Javascript dependencies for the project.
2. Install [Parcel Bundler](https://parceljs.org/getting_started.html) using the command <code>npm install -g parcel-bundler</code>. We will use to run and build our application.

# Run the Application
1. cd to src/main/webapp
2. run the command <code>parcel index.html</code>, where index.html is the **entry point** for our application. Specify <code>-p PORT_NUMBER</code> to change the port to run on. 

Check your terminal for a message indicating the build is running. Open a browser and navigate to the port it is being hosted on with ** localhost:PORTNUMBER**