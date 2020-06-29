[SQL Index Manager](https://github.com/sergiisyrovatchenko/SQLIndexManager) has been designed to efficiently maintain indexes within the current versions of Microsoft SQL Server and Azure SQL Database.

Paid analogues from [Devart](https://www.devart.com/dbforge/sql/index-manager/) and [RedGate](https://www.red-gate.com/products/dba/sql-index-manager/) have been taken for the main competitors in the development. At the same time, at the development stage, there was no task of thoughtlessly copying the existing functionality of competitors. The goal was to make a truly convenient software product that could be used by both beginners and experienced users.

In order to use SQL Index Manager, it is sufficient to compile the app from the [source](https://github.com/sergiisyrovatchenko/SQLIndexManager) or download the [latest release version](https://github.com/sergiisyrovatchenko/SQLIndexManager/releases) of the app, unzip the archive and run it. Administrator rights are not required when starting the application.

It is important to note that the application executable file does not have a digital signature, therefore, it may be necessary to mark it as "trusted" in the antivirus exclude list (encountered this problem when using Norton Internet Security).

### Quick start

When you run the application, the new connection window always opens at the beginning, in which you can specify to which server the connection will be made. The list of local SQL Server instances is determined from the settings in the registry. In this case, remote servers have to be specified manually.

![SQL Index Manager - New Connection](https://habrastorage.org/webt/l3/fz/c2/l3fzc2dxnwtzhagbupeessdipre.png)

Supported versions: Microsoft SQL Server 2019/2017/2016/2014/2012/2008R2 and Azure SQL Database.

When connecting to the server for the first time, a query will be sent to it to check the version of SQL Server and the necessary rights. Further, an attempt will be made to obtain a list of databases available for scanning.

![SQL Index Manager - Databases](https://habrastorage.org/webt/vy/rw/ho/vyrwhojgv9rghbt1nfoeiewumqe.png)

If the user has sysadmin rights, then extended information about the current state of the databases will be displayed. In the header, this shows information about free space on all available local drives.

Next, it is necessary to note the required databases for scanning, after which the selected databases will be sequentially describer taking into account the specified settings.

The describer mechanism is outlined [here](https://github.com/sergiisyrovatchenko/SQLIndexManager/wiki/Describer).