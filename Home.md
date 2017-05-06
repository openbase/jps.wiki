## Java Property Service Wiki
[![Build Status](https://travis-ci.org/openbase/jps.svg?branch=master)](https://travis-ci.org/openbase/jps?branch=master)
[![Build Status](https://travis-ci.org/openbase/jps.svg?branch=latest-stable)](https://travis-ci.org/openbase/jps?branch=latest-stable)

### Maven Artifact
```xml
<dependency>
    <groupId>org.openbase</groupId>
    <artifactId>jps</artifactId>
    <version>[3.1,3.2-SNAPSHOT)</version>
</dependency>
```

This project can be used to organize command line arguments which are passed during application startup. The arguments are organized as JPS-Properties which can comfortably accessed during application runtime. Additionally a dynamic info page is generated for each application which is using the JavaProperyService to get an overview about available properties.