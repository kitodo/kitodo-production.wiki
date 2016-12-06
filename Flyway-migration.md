# New Database
Run Maven's profile 'flyway' with goal 'migrate'.

Result table schema_version:
![schema_version table after migrate](http://i.imgur.com/cIU8cED.png)

# Existing Database
Run Maven's profile 'flyway' two times. First goal: 'baseline', second goal: 'migrate'.

Result table schema_version:
![schema_version table after baseline and migrate](http://i.imgur.com/5hQ7iKT.png)