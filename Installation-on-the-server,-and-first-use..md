> [!IMPORTANT]
> The plugin was tested only on the `server version 1.16.5 purpur` and developed also for the server version 1.16.5. Therefore, do not find a multi-version of the plugin.

> [!WARNING]
> Java 17 is Required for the plugin to work.
> Also, for the plugin to work correctly you will need to install LuckPerms on your server.


## `Initiation`
First, you need to download the .jar executable file, i.e. the plugin itself, and place it on the server at the following path: `server_path/plugins`
After that, you should start your server and the plugin will do everything for you.

### MySQL Configure
| Option | Value |
| ------ | ----- |
| `user`   | root  |
| `password` | Leave the field blank if the database does not have a password. |
| `name` | The name of the database, i.e. which repository to connect to. |
| `host` | The computer where the MySQL server is located. (ala host) |
| `port` | default port - 3306 |

# Other important settings
##### `settings.locale` - Choice of plugin localization. `(ru/en)`
##### `settings.default-reason` - Default punishment reason
##### `logs-settings.delete-log-element.filter` - Punishment removal selection filter.
##### `logs-settings.delete-log-element.storage-time` - The time  after which the penalty will be removed from the logs.
##### `logs-settings.delete-log-element.unloading-delete-elements` - Will deleted penalties be unloaded from history?
