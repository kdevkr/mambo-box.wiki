```sh
// OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
java -Xshare:off -jar app.jar
```

- JDK 12+ : Default CDS Archives
- https://netmarble.engineering/class-data-sharing-cds-and-layered-jar/