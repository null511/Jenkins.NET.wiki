```c#
private void StartJob(JenkinsClient client, string jobName)
{
    client.Jobs.Build(jobName);
}
```