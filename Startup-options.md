These options are used to override the ones in your `server.json` configuration. 
This is most useful when you want to override something inside a script.

In order to use them, just place those you want to use after specifying the `.jar` file. Example:
```shell
java -jar elytra-sdk.jar --port 25566
```

## Index

  - [--help](#--help--h)
  - [--version](#--version--v)
  - [--onlyPremium](#--onlypremium---onlinemode---online--p)
  - [--port](#--port--p)

### `--help`, `-h`

Show the help page. There you can see all available options, just like in this page.

##### Example: 
```shell
$ java -jar elytra-sdk.jar --help
```

<hr>

### `--version`, `-v`

See the current supported minecraft and protocol versions.

##### Example: 
```shell
$ java -jar elytra-sdk.jar --version
Minecraft Version: 1.15.2
Protocol Version: 578
```

<hr>

### `--onlyPremium`, `--onlinemode`, `--online`, `-P`

Change the onlyPremium status, if no value provided defaults to `true`.

##### Example: 
```shell
# Set onlyPremium to false
$ java -jar elytra-sdk.jar --onlyPremium false

# Set onlyPremium to true
$ java -jar elytra-sdk.jar --onlyPremium
```

<hr>

### `--port`, `-p`

Change the port the server listens on.

> A value is required for this options.

##### Example: 
```shell
# Change the port to 25566
$ java -jar elytra-sdk.jar --port 25566

# Specifying no value
$ java -jar elytra-sdk.jar --port
The option '--port' wasn't found or requires extra parameters.
```

<hr>
