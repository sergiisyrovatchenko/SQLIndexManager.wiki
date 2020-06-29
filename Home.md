[SQL Index Manager](https://github.com/sergiisyrovatchenko/SQLIndexManager) has been designed to efficiently maintain indexes within the current versions of Microsoft SQL Server and Azure SQL Database.

Paid analogues from [Devart](https://www.devart.com/dbforge/sql/index-manager/) and [RedGate](https://www.red-gate.com/products/dba/sql-index-manager/) have been taken for the main competitors in the development. At the same time, at the development stage, there was no task of thoughtlessly copying the existing functionality of competitors. The goal was to make a truly convenient software product that could be used by both beginners and experienced users.

In order to use SQL Index Manager, it is sufficient to compile the app from the [source](https://github.com/sergiisyrovatchenko/SQLIndexManager) or download the [latest release version](https://github.com/sergiisyrovatchenko/SQLIndexManager/releases) of the app, unzip the archive and run it. Administrator rights are not required when starting the application.

It is important to note that the application executable file does not have a digital signature, therefore, it may be necessary to mark it as "trusted" in the antivirus exclude list (encountered this problem when using Norton Internet Security).

When you run the application, the new connection window always opens at the beginning, in which you can specify to which server the connection will be made. The list of local SQL Server instances is determined from the settings in the registry. In this case, remote servers have to be specified manually.

![SQL Index Manager - New Connection](https://habrastorage.org/webt/l3/fz/c2/l3fzc2dxnwtzhagbupeessdipre.png)

Supported versions: Microsoft SQL Server 2019/2017/2016/2014/2012/2008R2 and Azure SQL Database.

When connecting to the server for the first time, a query will be sent to it to check the version of SQL Server and the necessary rights. Further, an attempt will be made to obtain a list of databases available for scanning.

![SQL Index Manager - Databases](https://habrastorage.org/webt/vy/rw/ho/vyrwhojgv9rghbt1nfoeiewumqe.png)

If the user has sysadmin rights, then extended information about the current state of the databases will be displayed. In the header, this shows information about free space on all available local drives.

Next, it is necessary to note the required databases for scanning, after which the selected databases will be sequentially describer taking into account the specified settings.

![SQL Index Manager - Settings](https://habrastorage.org/webt/cg/-q/ya/cg-qyao9faekhlogcddlur3qp_a.png)

The describer mechanism is outlined [here](https://github.com/sergiisyrovatchenko/SQLIndexManager/wiki/Describer).

After the scan is completed, you can select the required indexes for maintenance.

![SQL Index Manager - Selection](https://habrastorage.org/webt/dj/ck/2g/djck2goqav2dpx2jzyj4h0ctqla.png)

At the same time, it is possible for each particular case to choose its own operation.

![SQL Index Manager - Indexes](https://habrastorage.org/webt/kp/14/j6/kp14j6r0vccuclvkxn8st-d3ifg.png)

The grid supports the context menu and various options for customization.

![SQL Index Manager - Customization](https://habrastorage.org/webt/92/uq/r9/92uqr9ugnmfkq52yklr4anz3qdw.png)

When you click in the column heading, you can choose the action to display additional information about the indexes or to fine-tune the grid.

![SQL Index Manager - Context menu](https://habrastorage.org/webt/fw/01/ua/fw01uanwtzx0ywitongkirqshwe.png)

When you select the context menu in the data area, it is possible to filter the data in the grid by the current value, copy the value in the cell or change the maintenance operation for the currently visible lines.

![SQL Index Manager - Context menu](https://habrastorage.org/webt/zx/87/za/zx87za-yxjoz_ytj0fphmzgdohs.png)

In addition, the grid displays information about under-used indexes (green flag), duplicates (red flag) or partially overlapping indexes (yellow flag).

When all the required indexes are selected, you can perform real-time maintenance, copy scripts to the clipboard or to a file.

Please note, that settings apply only the next time you scan indexes.

You can stop index scanning or maintenance by clicking the button.

In addition, You can view the application activity log here. all information is duplicated in a file that can be found in the folder with the application running. The log is cleared every time the application starts.

You can reset the current settings of the main grid with this command or simply delete the file and restart the application.

After the service is completed, a brief statistic is shown how many indexes were processed, how many errors were, how much space was compressed due to the rebuild of the indices.