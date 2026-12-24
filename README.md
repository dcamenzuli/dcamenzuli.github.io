# DC's WoW Forever Companion

Landing page for the WoW: Forever companion apps and host service.

The page is served with GitHub Pages at https://dcamenzuli.github.io/

It links to these repos:

- [SuppleCompanion](https://github.com/dcamenzuli/SuppleCompanion) - portable Windows app with local app-data storage
- [HostSuppleCompanion](https://github.com/dcamenzuli/HostSuppleCompanion) - Windows host service, installer and checker script
- [RemoteSuppleCompanion](https://github.com/dcamenzuli/RemoteSuppleCompanion) - Windows and Android client with shared host sync

Download buttons use the `releases/latest/download` paths for fixed asset names. A small script on the page asks the GitHub API for the latest release of each repo and updates version badges and the host installer link. Static links remain in place if the API is rate limited or unavailable.

Update the static fallback versions and host installer link in `index.html` when a repo changes release names or adds a major feature.
