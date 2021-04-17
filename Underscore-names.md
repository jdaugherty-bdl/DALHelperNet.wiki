There is a standard conversion algorithm to convert POCO property names to underscore-cased database column names: all properties that have capital letters within the body of the property name will have an underscore placed before that capital letter. This applies to everything except the specific string "InternalId".

*Examples*
POCO Property|Database Underscore Name
-------------|------------------------
Active | active
CreateDate | create_date
MyObjectColumnName | my_object_column_name
InternalId | InternalId
MyObjectsInternalId | my_objects_InternalId
