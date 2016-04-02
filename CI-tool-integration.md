## Integration for

All examples assume you are already running the buildviz server.

#### [Go.cd](http://www.go.cd)

Sync existing history (see `--help` for details):

    $ java -cp buildviz-x.y.z-standalone.jar buildviz.go.sync http://$USER:$PW@localhost:8153/go

Individual pipeline stages will by default be synced as jobs, and thus multiple Go.cd jobs of a single stage will be aggregated together. This can be configured, see `--help` for details. To have the sync pick up test results, the JUnit XML report file [needs to be published](https://www.go.cd/documentation/user/current/configuration/dev_upload_test_report.html).

#### [Jenkins](http://jenkins-ci.org)

There is experimental support for syncing all Jenkins builds (see `--help` for details):

    $ java -cp buildviz-x.y.z-standalone.jar buildviz.jenkins.sync http://$USER:$PW@localhost:8080

The sync job will automatically pick up all builds (see `--help` for the sync start date). Test results published via Jenkins' *Publish JUnit test result report* option will be synced. Git repositories and build parameters as offered by the [Parameterized Trigger Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Parameterized+Trigger+Plugin) will be acknowledged as build inputs (to detect flaky builds).

#### [TeamCity](https://www.jetbrains.com/teamcity/)

*In development* (see `--help` for details):

    $ ./lein run -m buildviz.teamcity.sync http://$USER:$PW@localhost:8111 -p PROJECT_NAME