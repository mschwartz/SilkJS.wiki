Something like:

```javascript
Schema.add({
  name: 'Users',
  fields: [
    { name: 'userId', type: 'int', autoIncrement: true },
    { name: 'userGroupId', type: 'int' },
    { name: 'username', type: 'varchar', size: 64 },
    { name: 'password', type: 'varchar', size: 64 }
  ],
  primaryKey: 'userId',
  indexes: [
    'username'
  ],
  onCreate: function(o) {
    Schema.putOne({ username: 'admin', password: 'testing' });
  }
});
```

It has a Schema.getSchemaExtJs() method that returns an object with each Schema you add() as an ExtJS 3.x Record, indexed by the Schema "name".

It's object oriented as well:
```javascript
Schema.extend('Users', {
  name: 'ExtendedUsers',
  fields: [
   ...
  ]
});
```

It'll create an ExtendedUsers table with all the Users table fields plus the ExtendedUsers table fields.

If you edit a schema, adding, removing, altering a field definition, the Schema.change() method is automatically called (by add()).  The change() method does a "diff" of the schema definition and the table in the database and issues the appropriate MySQL commands (alter table, etc.) to make the database match the schema.  (SLICK!).

The Schema definitions can have an onLoad(o) and onPut(o) method.  The onPut() might JSON encode some field in the record that's an array or object (or complex thing).  The onLoad() method would do the reverse.

The Schema.where() function is really slick, too.

Consider Users table with field named usergroupId that you use to join with the UserGroups table:
```javascript
Schema.add({
   name: 'UserGroups',
   fields: [
    { name: 'usergroupId', type: 'int', autoIncrement: true },
    { name: 'usergroupTitle', type: 'varchar', size: 64 }
  ],
  primaryKey: 'usergroupId'
});
```

So you can generate a "WHERE" clause for an object that looks like this:

```javascript
var o = { username: 'admin', usergroupId: 1 };
var where = Schema.where('Users', o);
```

Or to do the join:

```javascript
var where = Schema.where('Users', o).concat(Schema.where('UserGroups', o);
var query = "SELECT * FROM Users,UserGroups WHERE " + where.join(' and');
var result = SQL.getDataRow(query);
```

Schema.putOne() takes a full or partial object.  Any fields in the schema but not in the partial object are filled in with appropriate defaults.  Like in the Users.onCreate method, a partial "User" record is passed to putOne() - not including userGroupId or userId fields...

So for the result above:
```javascript
Schema.putOne('UserGroups', result);
Schema.putOne('Users', result);
```
(stores to both tables)

The neat thing about schemas is that you can add additional members to the field definitions.  Like "Show column in grid" flag, the name of a validation function, etc.  The Schema.js singleton just ignores those fields, but you can use them as you see fit.

Schema.newRecord('Users') returns a Users record with default field values.  Fill them in and call putOne() and you have a record in the DB.

Schema.list() returns a data structure suitable for ExtJS 3.4 paging store.  Just JSON encode it and send it in response to the store's load() request.
