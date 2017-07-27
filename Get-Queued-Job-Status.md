When a Jenkins Job is started, it is first queued. The `queueItemNumber` can be found in the result returned by [Starting a Job](Starting-a-Job).

```c#
private JenkinsQueueItem GetQueuedJob(int queueItemNumber)
{
    return client.Queue.GetItem(queueItemNumber);
}
```

Once the job has been started, the build number can be retrieved from the queue item.
```c#
private int getQueuedJobBuildNumber(JenkinsBuildResult startJobResult)
{
    var queueItemNumber = buildResult.GetQueueItemNumber();
    return client.Queue.GetItem(queueItemNumber)?.Executable?.Number;
}
```