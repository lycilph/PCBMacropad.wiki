See more info here:
* https://blog.200-ok.com/posts/how-to-host-a-clickonce-installer-on-github/
* https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

Workflow is:
* Make changes (and fix bugs :-) )
* Publish changes using clickonce (profile: DeployForGithub.pubxml)
  * Commit and push changes
* When running the application, it should pickup the new version and install automatically