Functions (more details coming soon)

`DALHelper.DoDatabaseWork<T>(ConnectionEnum, Query, Parameters)`

`DALHelper.DoDatabaseWork<T>(Connection, Query, Parameters, [Transaction])`


Parameters

`ConnectionEnum` - custom enum for use in implementation of `IDALResolver`

`Query` - sql query

`Parameters` - Dictionary<string, object>

`Connection` - a previously opened sql connection (usually used in conjunction with transactions)

`Transaction` - sql transaction

