## gradle
### repo
```groovy
repositories {
    jcenter()
    // ... or add bintray repo
    maven {
        url 'https://dl.bintray.com/amvnetworks/amv-highmobility-cryptotool-wrapper' 
    }
}

// ...

dependencies {
    compile "org.amv.trafficsoft:amv-highmobility-cryptotool-wrapper:${version}"
}
```

## maven 
### repo
```xml
<repositories>
    <repository>
        <id>jcenter</id>
        <url>https://jcenter.bintray.com/</url>
    </repository>
    <!-- ... or add bintray repo -->
    <repository>
        <id>bintray-amvnetworks-amv-highmobility-cryptotool-wrapper</id>
        <name>bintray</name>
        <url>https://dl.bintray.com/amvnetworks/amv-highmobility-cryptotool-wrapper</url>
    </repository>
</repositories>

<!-- ... -->

<dependency>
  <groupId>org.amv.trafficsoft</groupId>
  <artifactId>amv-highmobility-cryptotool-wrapper</artifactId>
  <version>${version}</version>
</dependency>
```