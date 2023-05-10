Here is an example of how the data folder whould look like.

> Note: The logs folder will be created automatically on first launch 

```
data/
├─ logs/
│  ├─ 05-05-2023-19-29.log
│  ├─ 05-05-2023-19-23.log
├─ honeycomb-options.json
```

Here is an example `honeycomb-options.json` and an explenation of what every variable does.

```json
{
    "databaseIp": "",
    "databaseUsername": "",
    "databasePasswd": "",
    "port": ,
    "logLevel": ""
}
```

1. databaseIp - String - The connection string for your mongodb database - Example: `attendance-tracker.mongodb.net/attendance-tracker`, `123.456.789.01/arma-tracker`
2. databaseUsername - String - The username to log in to the database
3. databasePasswd - String - The password to log in to the database
4. port - Number - The port on which the web interface will be on. **If running in a docker image always set the port here to 8080**
5. logLevel - String - Can be either `TRACE`,  `INFO`, `WARN` or `ERROR` 

# Individual deployment with docker

For the purpose of this demostration we will assume the `data` folder is located in `/example/honeycomb`. To run the app in docker just run the command bellow
```sh
sudo docker run -d -p <PORT>:8080 -v /example/query/data:/app/data --name=honeycomb elduko1434/honeycomb:<VERSION>
```
Where `<VERSION>` is the version on docker hub you want to use and `<PORT>` is the port on which you want the web interface. If you want to use a self built image just replace `elduko1434/honeycomb:<VERSION>` with the ID of the image you built.