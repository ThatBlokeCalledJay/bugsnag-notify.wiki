## This page is still actively being updated

# Notify Bugsnag of a release

## Quick setup guide

All if these fields are defined by bugsnags build api. For more depth information about what and why, checkout Bugsnag's [docs](https://bugsnagbuildapi.docs.apiary.io/)

**Providing an AppVersion by Value**  
Simply enter your app version into the "App Version" field, or reference an environment variable e.g. `$(MyAppVersion)`.

![App Version Value](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/av-source-value.png)

**Providing an AppVersion by Json File**  
Select the json file that contains your Bugsnag AppVersion. This may be one of your project's  appsettings.json files. Then provide a path to the AppVersion inside your json file.

```
}
  "Bugsnag": {
    "ApiKey": "my-super-official-bugsnag-api-key",
    "AppVersion": "1.0.0",
    "AutoCaptureSessions": true
}
```

The path to AppVersion in the example above would be `Bugsnag.AppVersion`

![App Version Json File](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/av-source-file.png)

**Set the Bugsnag notify URL**  
The default url is `https://build.bugsnag.com/` but you may require a different URL if you are on-prem.

**Bugsnag Api key**  
Provide your Bugsnag Api key.

**Builder Name**  
This could be the name of the person who initiated the build or release. Azure DevOps provides a [predefined environment variable](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables) for this `$(Build.RequestFor)`  

**Release Stage**  
For example, Development, Production, Test etc.

## In more detail

### App Version Source

You can choose between `Value` and `Json File`. If you choose `Value`, you can simply enter the version into the App Version field, or reference an environment variable `$(MyVersionVariable)`. If you select `Json File`, you will need to provide a path to a file (this can be done by clicking on the [...] button), and a Json Property Path.

#### Json Property Path
This tells Bugsnag Notify where in your json object to locate Bugsnag's AppVersion property. You set the path to your property as you would in javascript when targeting an object's properties. For example, if your Bugsnag settings section looks like this  

```json
}
  "Bugsnag": {
    "ApiKey": "my-super-official-bugsnag-api-key",
    "AppVersion": "1.0.0",
    "AutoCaptureSessions": true
}
```

To target the property `AppVersion` and update it's value, you would set `Bugsnag.AppVersion` as your Property Path.

### Notification configuration

![Notify Fields](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/notify-fields.png)

### Include source control information

#### Supported Source Control Providers

If you use a supported source control provider e.g. GitHub, Bugsnag can provide you with some really useful, additional [features and information](https://docs.bugsnag.com/product/releases/releases-dashboard/). Setting this up Bugsnag Notify up couldn't be easier.

![Repo Info Git](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/repo-fields-git.png)

The first thing you may notice after setting this up is, you get some funky new links on your release cards, pointing back to your repo and the associated commit. 

![Bugsnag Release GitHub](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-release-git.png)
  
>For more help on this subject, you can checkout [Bugsnag's docs](https://bugsnagbuildapi.docs.apiary.io/#/introduction/source-control).

This is very cool, but unfortunately, Azure DevOps Git repos aren't supported by Bugsnag.  
  
But wait...

#### The Unofficial "Azure DevOps Git" Provider
As previously stated, Bugsnag doesn't support Azure DevOps Git as a source control provider, that's not to say they never will. If it means as much to you guys, as it does to me, you should probably let them know. In the meantime, Bugsnag Notify can offer a half-way solution in the form of the `Azure DevOps Git (unofficial)` provider.  

Using this provider, you can see from my Dashboard, Bugsnag is still asking me to provide source control information. 'Add links to source control'

![Source Control Provider](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-release-azgit.png)

but if you drill into the release, you will see, on the Metadata card, a link to my repo and the commit this release is associated with.

![DevOps Git Commit Meta](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/bugsnag-meta.png)

We may not be able to get the full feature-set using a DevOps repo, but we can still link a bug, to a release, to a commit, and this is what counts when tracking down the origin of a bug.  

To set this up, choose `Azure DevOps Git (unofficial)` from the Source Control Provider list, and fill in the required fields as you would for a supported provider, obviously using your DevOps repo url. For my Revision value, I have chosen to use the [predefined build variable](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables?view=azure-devops&tabs=yaml) `Build.SourceVersion` which is basically the commit id that triggered the pipeline.

![Source Control Provider](https://thatblokecalledjay.blob.core.windows.net/public-images/bn/repo-fields.png)

The setup is pretty much the same as it would be for GitHub or BitBucket, the difference is, as you've seen above, how the information is used and what Bugsnag does with it. Bugsnag Notify as taking the repository information, generating a url which points back to our commit, and passes it to Bugsnag as metadata.

