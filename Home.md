# FAQ

### How can I upload multiple JUnit XML files?

Generate a joint XML file. 

```sh
$ find . -name "*.xml" -exec xmllint --xpath "testsuites/*| testsuite" {} + \
  | (echo '<?xml version="1.0" encoding="UTF-8"?>' && echo '<testsuites>' && cat && echo '</testsuites>') \
  > joined_xml
$ mv joined_xml joined.xml # Avoid the output being mixed up with the input
```

Or if all you have is basic Unix commands: https://gist.github.com/cburgmer/adefa258c967613baf9f

### Can I have the standalone JAR, please?

```sh
$ ./lein ring uberjar
$ java -jar target/buildviz-*-standalone.jar
```

### Also can I run the Go.cd sync script from the standalone?

```sh
$ java -cp target/buildviz-*-standalone.jar buildviz.gosync
```

### I'd like to change the port

```sh
PORT=4000 java -jar target/buildviz-*-standalone.jar
```
