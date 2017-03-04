### Roadmap towards v1.0

Roadmap is categorized into two `Must-To-Have` and `Good-To-Have`. 

It defines the priority, `Must-To-Have` surely makes it to aah framework before/in v1.0 and `Good-To-Have` may or may not be in v1.0, however eventually it will be added to the aah framework.

#### Must-To-Have
- [ ] Development Hot-Reload (only GOPATH and aah project. --No GOROOT--)
- [ ] Production Hot-Reload for configs (i18n and routes) and views
- [ ] Auto Binding for Request to Controller
- [ ] Event Listeners
- [ ] Server-Sent Events (SSE) [reference](https://www.w3.org/TR/2009/WD-eventsource-20091029/)
- [ ] Websocket
- [ ] Cookie, Session and Session Store
- [ ] Security RBAC
- [ ] Controllers `Namespace` or `Sub Package` support
   - Note: currently framework support multiple sub packages with in controllers package. However it has limitations.
        - You cannot register controller with package into `routes.conf`
        - Controller Name must be unique even though it reside in sub packages
- [ ] Sitemap using routes.conf (with exclude filter option, add URL option)

#### Good-To-Have
- [ ] Out-of-the-box third party custom template engine support (amber, pongo2, Jade)
- [ ] Request Access Log
- [ ] Request Parameter value mask while logging
- [ ] Add support for `http.Handler` and `http.HanderFunc` in the middleware flow


Share your suggestion or proposal for new feature and improvement via [aah framework Mailing List](https://groups.google.com/forum/#!forum/aahframework)