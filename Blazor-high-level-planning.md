# Outline

* [ ] Blazor (landing page; content: TOC, define & describe Blazor, docs issues, filing bugs/suggestions in Blazor repo, link repo release notes)
  * [ ] Build your first Blazor app (tutorial format; VS-based; standalone app; downloadable sample)
  * [ ] Introduction to Blazor (Ref: [Steve's post](http://blog.stevensanderson.com/2018/02/06/blazor-intro/))
    * [ ] Advanced Blazor concepts (Ref: Advanced technical content from Steve's post; WebAssembly compilation modes)
  * [ ] Get started with Blazor (Ref: README): Prereqs, Build, Run tests, Run end-to-end tests, Run all tests, Build VS tooling, Use VS tooling
  * [ ] Blazor tutorials
    * [ ] Build a Blazor app with Visual Studio
    * [ ] Build a Blazor app with Visual Studio for Mac
    * [ ] Build a Blazor app with Visual Studio Code
    * [ ] Build a Blazor app with the .NET Core CLI
    * [ ] Build a client-server Blazor solution with Visual Studio
    * [ ] Build a client-server Blazor solution with Visual Studio for Mac
    * [ ] Build client-server Blazor projects with Visual Studio Code
    * [ ] Build client-server Blazor projects with the .NET Core CLI
  * [ ] Blazor fundamentals
    * [ ] Razor concepts for Blazor (specifically for Blazor, if any; link to Razor docs for the rest)
    * [ ] Blazor Components (DI)
    * [ ] Blazor JavaScript and TypeScript interop
    * [ ] Blazor Render Fragments
    * [ ] Blazor layouts
    * [ ] Blazor server-side rendering
    * [ ] Blazor routing
    * [ ] Blazor lifecycle (with StateHasChanged)
    * [ ] Blazor app and session state (https://github.com/aspnet/Blazor/pull/205)
    * [ ] Blazor databinding and validation
    * [ ] Blazor event binding
    * [ ] Logging in Blazor
    * [ ] Error handling in Blazor
  * [ ] Test and debug Blazor apps
    * [ ] Blazor development-time testing ([live reloading \#193](https://github.com/aspnet/Blazor/pull/193))
    * [ ] Blazor unit testing
  * [ ] Data access in Blazor
  * [ ] Security in Blazor
  * [ ] Performance in Blazor
  * [ ] Host and deploy Blazor apps
    * [ ] Blazor standalone deployments
      * [ ] Host Blazor on the Azure CDN
      * [ ] Host Blazor on a file server
      * [ ] Host Blazor on GitHub Pages
    * [ ] Blazor client-server deployments (Tap *Servers*, *Hosting*, and *Host and deploy* topics in ASP.NET Core docs)
      * [ ] Host Blazor on Windows with Azure App Service
      * [ ] Host Blazor on Windows with IIS
      * [ ] Host Blazor on Linux with Nginx
    * [ ] Blazor directory structure
    * [ ] Deployment of Blazor to non-WebAssembly browsers (asm.js)
  * [ ] Blazor troubleshooting
    * [ ] Blazor common errors reference

# Notes

* Blazor docs to appear in the [Client-side development node](https://docs.microsoft.com/en-us/aspnet/core/client-side/) of the aspnet/Docs repo.
* Blazor topics titles will contain "Blazor" as the technology name (and not "ASP.NET Core"). Where possible, the name will be prefixed to the content name (e.g., "Blazor components", "Blazor Security," "Blazor Routing"). In some cases, "Blazer" will probably work better as a post-fix (e.g., "Host and deploy Blazor apps"). In some cases, "Blazor" works better inline (e.g, "Build a Blazor app with Visual Studio"). Links within topics will not include "Blazor" (e.g., "To learn more, see the \[Components](xref:xxxx) topic.").
* No doc stubs
* "*Blazor is preview*" INCLUDE notice on every topic
* No work-in-progress or upcoming features lists
* Rely on the existing [aspnet/Docs Contribute page](https://github.com/aspnet/Docs/blob/master/CONTRIBUTING.md)
* Developers land on *Build your first Blazor app* from the .NET site pages
* Release notes will be maintained in the Blazor repo
* FAQ will be maintained in the Blazor repo Wiki

# Topic development sequence

The following topics will be created on a `blazor` branch, reviewed, and approved. When all six are ready, `blazor` branch will be merged into `master`. This is a suggestion: Topic selection is TBD.

1. Landing page (PR 1)
1. Introduction: Index (PR 1)
1. Get started: Index (PR 1)
1. Build your first Blazor app (PR 2)
1. Tutorials: Index (PR 3)
1. Tutorials: Build a Blazor app with Visual Studio (PR 3)
1. Tutorials: Build a client-server Blazor solution with Visual Studio (PR 4)
1. Host and deploy: Index (PR 5)
1. Troubleshooting: Index (PR 6)