# Questions buildviz is trying to answer

This page adds some background to the graphs offered by buildviz. As they are linked from within the tool, please only change the title of the following questions if you are willing to make a pull request :) Do feel free though to extend the answers and provide your own experience.

## Runtime

### When are we getting final feedback on changes?

Continuous Integration and Continuous Delivery both stress the importance of a rapid feedback loop (http://www.martinfowler.com/articles/continuousIntegration.html#KeepTheBuildFast). We only know if a change is any good once it passed all our checks and gates. The faster your pipeline does that, the faster you can move on.

### Has a job gotten considerably slower?

One job's runtime can have a big impact on the overall pipeline's speed (see [When are we getting final feedback on changes?](#when-are-we-getting-final-feedback-on-changes)), especially if it is a bottleneck. Having an eye on which part is getting slower will help mitigating the creeping slowdown of the pipeline.

### Has a job gotten suspiciously fast?

One job starting to become fast very quick might be a godsend, or just a broken configuration.

## Failure

### What is the general health of the build system?

A broken build means something is wrong. While broken production code is going to introduce a bug once gone live, broken test implementation on the other hand means one sanity check less, and over time less trust in the build/test system (["Broken Window syndrome"](https://pragprog.com/the-pragmatic-programmer/extracts/software-entropy)). Either way, [fix broken builds immediately](http://www.martinfowler.com/articles/continuousIntegration.html#FixBrokenBuildsImmediately).

### How much are we stopping the pipeline?

Failing builds require our manual intervention, pausing and delaying the things we are currently working on. A breaking build commonly halts the pipeline, preventing further testing of any subsequent changes.

While failing builds and tests provide a massively important value, too many failures might indicate a deeper issue.

### How quickly can we resume the pipeline after failure?

A failing test or build will need time to be understood and investigated. This is then followed by time to fix the issue and then by the re-run of the job and all previous stages which add on to the overall time. If this process takes too long, not only does it take up much of the inspecting party's time but will also impede any other users of the pipeline.

### What needs most manual intervention?

Similar to [How much are we stopping the pipeline?](#how-much-are-we-stopping-the-pipeline), most if not all failures need manual intervention, cutting into development time. Some of the more often failing jobs might be exposing underlying issues. One thing is fore sure: If the job fails too often for no good reason, folks will start just re-running it in the hope it passes next time. It only goes downhill from there.

### Where do we receive either not so valuable or actually very valuable feedback?

A failing test can be a false or a true positive. We want to minimise the former and maximise the latter. A job that fails often is either inherently badly built, or just really efficient. Either way, it probably makes sense to understand the underlying source for the failures.