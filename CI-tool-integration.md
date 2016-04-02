## Integration for

Given that you downloaded the jar:

#### [Go.cd](http://www.go.cd)

Sync existing history (see `--help` for details):

    $ java -cp buildviz-x.y.z-standalone.jar buildviz.go.sync http://$USER:$PW@localhost:8153/go

#### [Jenkins](http://jenkins-ci.org)

There is experimental support for syncing all Jenkins builds (see `--help` for details):

    $ java -cp buildviz-x.y.z-standalone.jar buildviz.jenkins.sync http://$USER:$PW@localhost:8080

#### [TeamCity](https://www.jetbrains.com/teamcity/)

*In development* (see `--help` for details):

    $ ./lein run -m buildviz.teamcity.sync http://$USER:$PW@localhost:8111 -p PROJECT_NAME