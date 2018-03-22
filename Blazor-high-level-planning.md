# Outline

**BOLD** topics written for 0.1.0 release.
Sections marked \* (asterisk) written for 0.1.0 release.

* [ ] **ASP.NET Core Blazor** (landing page; content: TOC, define & describe Blazor, link out .NET site *Get started* (set up) content; docs issues, filing bugs/suggestions in Blazor repo, link repo release notes)
  * [ ] **Build your first Blazor app** (app name: **MyBlazorApp**; IDE agnostic xplat format; client-server projects; downloadable sample)
  * [ ] **Introduction to Blazor** (Ref: [Steve's post](http://blog.stevensanderson.com/2018/02/06/blazor-intro/))
    * [ ] Advanced Blazor concepts (Ref: Advanced technical content from Steve's post; WebAssembly compilation modes)
  * [ ] **Create Blazor components** (Index topic to hold all initial content)
    - Using Razor\*
    - Server-side rendering in code
    - Inline vs code behind\*
    - Event handling\*
    - Data binding and validation\*
    - Rendering child content\* (later, render fragments)
    - Building reusable component libraries
    - Logging
    - Error handling
  * [ ] **Use Blazor components** (Index topic to hold all initial content)
    - Providing parameters\*
    - Specifying child content\*
    - Routing\*
  * [ ] Built-in Blazor components
    - NavLink
  * [ ] **Blazor layouts**
    - Defining layouts\*
    - Using layouts\*
  * [ ] **Dependency injection in Blazor**
    - Configuring services\*
    - Resolving services\*
    - Built-in services\*
  * [ ] Blazor app and component life cycle
    - StateHasChanged
  * [ ] JavaScript and TypeScript interop in Blazor
  * [ ] Blazor app and session state (https://github.com/aspnet/Blazor/pull/205)
  * [ ] Test and debug Blazor apps
    * [ ] Blazor development-time testing ([live reloading \#193](https://github.com/aspnet/Blazor/pull/193))
    * [ ] Blazor unit testing
  * [ ] Blazor data access
  * [ ] Blazor security
  * [ ] Blazor performance
  * [ ] **Host and deploy Blazor**
    - Link *Servers*, *Hosting*, and *Host and deploy* topics in ASP.NET Core docs to cover server-side deployment
    - Standalone deployments\* (if needed, notes on Azure CDN, file server, GitHub Pages)
    - Hosting in ASP.NET Core\*
    - Publishing\*
    - IL trimming\*
    * [ ] Blazor directory structure
    * [ ] Deployment of Blazor to non-WebAssembly browsers (asm.js)
  * [ ] **Troubleshoot Blazor**
    * [ ] Blazor common errors reference

# Notes

* Blazor docs to appear in the [Client-side development node](https://docs.microsoft.com/en-us/aspnet/core/client-side/) of the aspnet/Docs repo.
* Blazor topics titles will contain "Blazor" as the technology name (and not "ASP.NET Core"). Where possible, the name will be prefixed to the content name (e.g., "Blazor components", "Blazor Security," "Blazor Routing"). In some cases, "Blazor" works better inline (e.g, "Build a Blazor app with Visual Studio"). Links within topics won't include "Blazor" (e.g., "To learn more, see the \[Components](xref:xxxx) topic.").
* No doc stubs
* "*Blazor is preview*" INCLUDE notice on every topic
* No work-in-progress or upcoming features lists
* Rely on the existing [aspnet/Docs Contribute page](https://github.com/aspnet/Docs/blob/master/CONTRIBUTING.md)
* Developers land on *Build your first Blazor app* from the .NET site pages
* Release notes will be maintained in the Blazor repo
* FAQ will be maintained in the Blazor repo Wiki

# Topic development sequence

The following topics will be created on a `blazor` branch, reviewed, and approved. When 0.1.0 is released, the `blazor` branch will be merged into `master`.

1. ASP.NET Core Blazor (landing page) (PR 1)
1. Introduction to Blazor: Index (PR 2)
1. Build your first Blazor app (PR 3)
1. Create Blazor components (PR 4)
1. Use Blazor components (PR 5)
1. Blazor layouts (PR 6)
1. Dependency injection in Blazor (PR 7)
1. Host and deploy Blazor: Index (PR 8)
1. Troubleshoot Blazor: Index (PR 9)