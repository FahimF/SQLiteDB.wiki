* How do I create a blank SQLite database?

    You can use something like the [SQLite Manager extension](https://addons.mozilla.org/en-US/firefox/addon/sqlite-manager/) for Firefox. Or, you can use any of the commonly available SQLite front end tools such as:

    * [SQLite Database Browser](https://github.com/sqlitebrowser/sqlitebrowser)
    * [Base](http://menial.co.uk/base/)
    * [SQLiteStudio](http://sqlitestudio.pl/)
    * [MesaSQLite](http://www.desertsandsoftware.com/wordpress/?page_id=17)
    * [SQLiteManager](http://www.sqlabs.com/)

* Do you plan to add support for SQLite's bind API methods?

    No. Currently, there are no plans to add support for the bind methods since you can easily create an SQL statement with variables by simply creating a String with the appropriate variable values inserted where necessary. For example:

    `let name = "John"`  
     `let sql = "SELECT * FROM clients WHERE name=\(name)"`