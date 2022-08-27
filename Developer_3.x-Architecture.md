# System Architecture

This documentation is work in progress. Please consult the [Javadoc](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Javadoc) or [contact the developer team](https://maillist.slub-dresden.de/cgi-bin/mailman/listinfo/kitodo-developer).

Below you will find some fragments regarding the system architecture of Kitodo.Production.

## Data types

### Entity

This data type is used for communication with database. There are defined two abstract classes: BaseBean and BaseIndexedBean BaseBean is extended by entities which are stored only in database and by abstract BaseIndexedBean. All beans classes which are stored both in database and index extend BaseIndexedBean class.

![entity](https://user-images.githubusercontent.com/66619864/187025956-3d725ad2-d8d6-41d7-a791-93759ff70d35.png)

