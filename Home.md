# Watson Dialog c# Wrapper
### Current Project State: 
_First solution - Needs code comments, refactoring assessment and improved documentation._

### Project Overview:
This project contains a Watson Dialog service communication class as well as an example c# MVC controller//view bundle.

The class gives you access to the commands provided by the java and node.js wrapper but for those of us that need/want this in a c# environment.  

The controller and view examples are basic.Also some actions would likely be moved to other areas/controllers for security or functionality benefits. This is intended to provide a working examples that once added to your project provides
* An area to upload an XML file (including the usual CRUD actions)
* A basic conversation window


NOTE: if you drag and drop these files in to your project remember to change things like namespaces etc to ensure it all plays nicely!


You will need to add some configuration to your webconfig file. An example of this is included within the project. 

You will need credentials from IBM bluemix. http://www.ibm.com/cloud-computing/bluemix/