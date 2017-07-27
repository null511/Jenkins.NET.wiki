```c#
private string GetArtifact(JenkinsClient client, string jobName, int buildNumber, string fileName)
{
    using (var stream = client.Artifacts.Get(jobName, buildNumber.ToString(), fileName))
    using (var reader = new StreamReader(stream)) {
        return reader.ReadToEnd();
    }
}
```