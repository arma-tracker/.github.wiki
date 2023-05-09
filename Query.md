Here is an example of how the data folder whould look like where for our example the `data` folder will be located in `/example/query`.

> Note: The logs folder will be created automatically on first launch 

```
data/
├─ logs/
│  ├─ 05-05-2023-19-29.log
│  ├─ 05-05-2023-19-23.log
├─ query-options.json
```

Here is an example `query-options.json` and an explenation of what every variable does.

```json
{
    "serverIp": "",
    "databaseIp": "",
    "databaseUsername": "",
    "databasePasswd": "",
    "cronTimezone": "",
    "missionTimes": []
    "logLevel": ""
}
```

1. serverIp - String - The connection string for your mongodb database - Example: `123.456.789.01` - **This has to be an IP and not a domain.**
2. databaseIp - String - The connection string for your mongodb database - Example: `attendance-tracker.mongodb.net/attendance-tracker`, `123.456.789.01/arma-tracker`
3. databaseUsername - String - The username to log in to the database
4. databasePasswd - String - The password to log in to the database
5. cronTimezone - String - The timezone cron will use - [List of timezones](https://gist.github.com/alejzeis/ad5827eb14b5c22109ba652a1a267af5). Make sure to use the values in the third column
6. missionTimes - Array of strings - A list of sting in the GNU Cron format which determin when the query will log the server state to the database - Example: 
```json
"missionTimes": [
    "59 14 12 * * SAT",
    "59 11 16 * * SUN"
]
```
> Note: Make sure to set the seconds field to 59 since anything else causes extremely weird behaviour
7. logLevel - String - Can be either `TRACE`,  `INFO`, `WARN` or `ERROR` 