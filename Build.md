To build the project simply execute the `build` gradle task:
```bash
./gradlew clean build
```

## IDE
this library uses lombok. enable annotation processing in your ide.
```bash
./gradlew installLombok
```

## Create A Release
```bash
./gradlew final -Prelease.scope=patch|minor|major
```

## Release To Bintray
```bash
./gradlew clean build bintrayUpload
    -Prelease.stage=final
    -Prelease.scope=patch
    -PreleaseToBintray
    -PbintrayUser=${username}
    -PbintrayApiKey=${apiKey} 
```

## Release To Local Repository
```bash
./gradlew clean build publishToMavenLocal
```
