# Wie müssen Module aussehen?

Each module needs to contain pom.xml and src folder. Main module (Kitodo) should have included dependencies to all other modules. They all are equal in hierarchy but the aim is to use Kitodo module as a core module.

Name of artifactId: kitodo-moduleFunction
Name of groupId: org.kitodo.moduleFunction

Name of all modules should start from big letter e.g. Kitodo → probably more appropriate name would be Core or something like that.

# Unterschied modul/plugin klären

Modules are placed inside main Kitodo (kitodo-production) project.
Plugins are separated projects. Basically I think it is better to create plugins as separate projects and add them as jar files to kitodo-production in future. Main problem is high dependencies on main code of kitodo-production. Right now it would be already big success if we would be able add this plugins as modules in kitodo-production project. Parts of code, which we call right now plugins, should be added to the project as a packages and in next steps extracted as a modules (of course after remove all class dependencies). We don't need plugins if we our not going to share this plugins as separated projects. In that case better is just keeping everything as modules in main project.

# Was wird von Maven vorgeschrieben?

Maven requires that every child module contains information about parent (parent is defined in pom.xml, which is placed on project level). Pom.xml on project level requires to have declared list of all child modules. It is advisable to avoid submodules in modules → keep only one level parent - child.

Modules which are equal to each other in hierarchy needs to have added dependencies to other modules (only used ones). This point forces us to decouple existing code (really hard to do). Test shows that right now in the code are only 2 classes (encryption), which can be easily taken out to separate module. Getting any other functionality out of Kitodo module was not possible. It has finished with the moving of all classes and resources from one module to another. It was caused by the problem with cyclic references. First important task is to separate the main core of the project, which is responsible for communication with the server and running of the whole kitodo-production.

# Wie können Schnittstellen aussehen?

They need to give easy access to functionalities provided by modules.
