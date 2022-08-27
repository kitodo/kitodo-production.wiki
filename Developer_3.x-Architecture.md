# System Architecture

This documentation is work in progress. Please consult the [Javadoc](https://github.com/kitodo/kitodo-production/wiki/Developer_3.x-Javadoc) or [contact the developer team](https://maillist.slub-dresden.de/cgi-bin/mailman/listinfo/kitodo-developer).

Below you will find some fragments regarding the system architecture of Kitodo.Production.

## Data types

### Entity

This data type is used for communication with database. There are defined two abstract classes: BaseBean and BaseIndexedBean BaseBean is extended by entities which are stored only in database and by abstract BaseIndexedBean. All beans classes which are stored both in database and index extend BaseIndexedBean class.

![entity](https://user-images.githubusercontent.com/66619864/187025956-3d725ad2-d8d6-41d7-a791-93759ff70d35.png)

### Type

This data type is used for communication with ElasticSearch index. All type classes extend BaseType class. Type classes produce JSON objects which are converted to HTTP entities and in that form send to the ES server.

![type](https://user-images.githubusercontent.com/66619864/187025975-ac9270c7-e207-4442-80f8-7893540246d1.png)

### Data Transfer Object

This data type is used for communication with frontend. All DTO classes extend BaseDTO class. Only indexed objects have DTO classes (indexed - beans which extend BaseIndexedBean). Data used for them is extracted from JSON objects returned as search results from ES index. All attributes are set up in data service classes (e.g. ProcessService).

### UML Diagram

![uml_diagram](https://user-images.githubusercontent.com/66619864/187025991-1d30bc18-90e3-4d9d-bdee-3eddbb47350a.png)

## Modification of data

Scenario: New column to database was inserted.

1. Add new attribute to Entity class (XxxxBean) with get/set methods.
2. Write flyway migration.
3. Add new JSON key in createDocument method of XxxxType class.
4. Adjust test for this method.
5. Update mapping for ElasticSearch index.
6. Add new attribute to DTO class (XxxxDTO) with get/set methods.
7. Add usage of the setter in method convertJSONObjectToDTO of XxxxService class.
8. Update frontend page with usage of the new attribute.
9. Run application and recreate index (drop mapping, create new mapping, reindex data).

## FileManagement

FileManagementInterface is used for file management. It contains two methods: retrieve it takes a file path and returns the file to which this path has pointed. save it takes a file and saves it to the given path and it returns a boolean if saving was successful or not.

![filemanagement](https://user-images.githubusercontent.com/66619864/187026098-0a75c08d-6b9a-40f7-b736-05dc4e6985ad.png)
