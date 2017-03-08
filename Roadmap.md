### Roadmap towards v1.0

Roadmap is categorized into two `Must-To-Have` and `Good-To-Have`. 

It defines the priority, `Must-To-Have` surely makes it to aah framework before/in v1.0 and `Good-To-Have` may or may not be in v1.0, however eventually it will be added to the aah framework.

#### Must-To-Have
- [ ] Hot-Reload for Development (only GOPATH and aah project. --No GOROOT--)
- [ ] Auto Binding for Request to Controller
- [ ] Event Listeners
- [ ] Server-Sent Events (SSE) [reference](https://www.w3.org/TR/2009/WD-eventsource-20091029/)
- [ ] Websocket
- [ ] Cookie, Session and Session Store
- [ ] Security RBAC
- [ ] Bytes Streaming support
- [ ] JSON and XML streaming support
- [ ] Jobs Scheduler
- [ ] Gzip support for response
- [ ] Cookie and Session
- [ ] Config support for set Keep Alive and Max Header bytes size
- [ ] TestSuites for integration and unit test case
- [ ] Expose Request & Response Life Cycle as Events for server extensions
- [ ] Controllers `Namespace` or `Sub Package` support
   - Note: currently framework support multiple sub packages with in controllers package. However it has limitations.
        - You cannot register controller with package into `routes.conf`
        - Controller Name must be unique even though it reside in sub packages


#### Good-To-Have
- [ ] Out-of-the-box third party custom template engine support (amber, pongo2, Jade)
- [ ] Production Hot-Reload for configs (i18n and routes) and views
- [ ] Request Access Log
- [ ] Mask Request Parameters by field name while logging
- [ ] Add support for `http.Handler` and `http.HanderFunc` in the middleware flow
- [ ] Google Sitemap using routes.conf (with exclude filter option, add URL option)
- [ ] Package based log support
- [ ] Models - using third party library or build layer around to support multiple -- Need to Decide --


Share your suggestion or proposal for new feature and improvement via [aah framework Mailing List](https://groups.google.com/forum/#!forum/aahframework)