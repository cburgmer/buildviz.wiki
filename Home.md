# FAQ

### What do I need to know about the Jenkins build sync?

*(Starting with 0.8.0)* The sync job will automatically pick up all builds (see `--help` for the sync start date). Test results published via Jenkins' *Publish JUnit test result report* option will be synced. Git repositories and build parameters as offered by the [Parameterized Trigger Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Parameterized+Trigger+Plugin) will be acknowledged as build inputs (to detect flaky builds).

### What do I need to know about the Go.cd build sync?

Individual pipeline stages will by default be synced as jobs, and thus multiple Go.cd jobs of a single stage will be aggregated together. This can be configured, see `--help` for details. To have the sync pick up test results, the JUnit XML report file [needs to be published](https://www.go.cd/documentation/user/current/configuration/dev_upload_test_report.html).

### Help, my tests don't generate JUnit XML!

*(Starting with 0.8.0)* Buildviz can take in test results in a simple JSON format:

```json
[
    {
        "name": "My test suite",
        "children": [
            {
                "classname": "My class under test",
                "name": "My test",
                "runtime": 42,
                "status": "fail"
            }
        ]
    }
]
```

Please don't forget the appropriate header: `Content-Type: application/json`.

### How can I upload multiple JUnit XML files?

Generate a joint XML file, then upload that file. 

```sh
$ find . -name "*.xml" -exec xmllint --xpath "testsuites/*| testsuite" {} + \
  | (echo '<?xml version="1.0" encoding="UTF-8"?>' && echo '<testsuites>' && cat && echo '</testsuites>') \
  > joined_xml
$ mv joined_xml joined.xml # Avoid the output being mixed up with the input
```

Or if all you have is basic Unix commands: https://gist.github.com/cburgmer/adefa258c967613baf9f

### I'd like to change the port

```sh
PORT=4000 java -jar buildviz-*-standalone.jar
```

### ... the directory where the data is stored

```sh
BUILDVIZ_DATA_DIR=/my/directory java -jar buildviz-*-standalone.jar
```

### ... the title it is showing

```sh
BUILDVIZ_PIPELINE_NAME="My Project" java -jar buildviz-*-standalone.jar
```