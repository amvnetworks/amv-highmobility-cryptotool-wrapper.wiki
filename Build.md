To build the project simply execute the build gradle task:```bash
./gradlew clean build
```

## Create A Release
```bash
./gradlew final -Prelease.scope=patch|minor|major
```

## release to bintray
```bash
./gradlew clean build bintrayUpload
    -Prelease.stage=final
    -Prelease.scope=patch
    -PreleaseToBintray
    -PbintrayUser=${username}
    -PbintrayApiKey=${apiKey} 
```

## release to local repository
```bash
./gradlew clean build publishToMavenLocal
```

## ide
this library uses lombok. enable annotation processing in your ide.
```bash
./gradlew installLombok
```