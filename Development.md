# Development

- **NodeJS 5.0.0+** is required
- **Java 8+** is required

## Build: Zip

```shell
$ ./build.sh ${VERSION_NO}  # e.g 0.0.1
```

## Build: Docker Image

```shell
$ sbt docker 
```
 
## Test: kafkalot-storage

```shell
$ sbt "project kafkalot-storage" "test"
```

## Test: kafkalot-ui

```shell
$ cd kafkalot-ui
$ npm run test
```
