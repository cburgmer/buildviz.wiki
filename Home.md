# FAQ

### How can I upload multiple JUnit XML files?

Generate a joint XML file. 

```sh
$ find . -name "*.xml" -exec xmllint --xpath "testsuites/*| testsuite" {} + \
  | (echo '<?xml version="1.0" encoding="UTF-8"?>' && echo '<testsuites>' && cat && echo '</testsuites>') \
  > joined_xml
$ mv joined_xml joined.xml # Avoid the output being mixed up with the input
```