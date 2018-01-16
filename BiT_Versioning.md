# BiT Versioning

As BiT grows there will be breaking changes at some point. We aim to keep these changes to an absolute minimum.

You can discover the currently supported versions for BiT at the following route:

[Click here](https://bit.blockpool.io/versions)

You can address a specific version by adding the version number to the url. If you leave the version number out you will always use the latest version.

```
https://bit.blockpool.io/v1/utilites/systemstatus
https://bit.blockpool.io/utilities/systemstatus
```

If a breaking change is planned for a future release then responses to that endpoint will have a header added "deprecation-warning" which will contain instructions about the plans for the removal of the endpoint. We will endeavor to always provide at least six months warning, and leave backwards compatibility in for at least this long, before removing any functionality.

A list of "To Be Deprecated" can be found below.