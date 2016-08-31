## Purpose of logging and visualisation of instance's load

Possibility to see in convenient timeline form loading of instances for some period to analyze by human work of LB logic.

## Description of logging messages format

### Logging of instance's CPU usage

- DFM of particular instance logs CPU usage each N seconds.
- The log message is Object where key is component's name and value is Number — Percents of CPU used by the component.
- Quantity of components is variable, and depends on curently started components at the instance.
- Every currently running component is present in the log message even its value is 0.
- Components names can be one of these `dev`, `dep`, `dfc` for now, but maybe it can be enhanced in future (for example `mongodb`, etc.).

Example:

```js
// first invokation (dev and dfc are up)
{
    dev : 20.3,
    dfc : 0
}

// second invokation
{
    dev : 70,
    dfc : 0
}

// thrird invokation (now dfc is stopped)
{
    dev : 15.1
}
```


### Logging of requests

- requests are logged as they come, but there can be delays cause of buffering
- each request log message is Object with the parameters:
    - `time` {Number} UNIX time in seconds
    - `instance` {String} id of instance where the request is redirected
    - `tenant` {String} tenant id (that was defined from the request)
    - `component` {String} component name (`dev`, `dep`, etc)
    - `url` {String}

Example:

```js

{
    time      : 1472676100,
    instance  : 'one',
    tenant    : 'test',
    component : 'dev',
    url       : 'http://dfx.host:3000/studio/test/login'
}

```
