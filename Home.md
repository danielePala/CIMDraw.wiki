# Home

**CIMDraw** is a simple web application to view IEC CIM files (**[ENTSO-E CGMES profile](https://www.entsoe.eu/major-projects/common-information-model-cim/cim-for-grid-models-exchange/standards/Pages/default.aspx), node-breaker representation**). Basic editing is also possible.

## Resources

- [Introduction](https://github.com/danielePala/CIMDraw/blob/master/README.md)
- [Code architecture and API reference](API)
- [Examples](Examples)
- [Geometry notes](Geometry)

## Local usage and development

Browsers enforce strict security permissions to prevent you from reading files out of the local file system. To use or develop CIMDraw locally, you must run a local web server rather than using file://…. Node’s http-server is recommended. To install:

```bash
npm install -g http-server
```

To run:

```bash
http-server & 
```

This will start the server on http://localhost:8080 from the current working directory.

