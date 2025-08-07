# krakend-apigateway

## Overview

You can find KrakenD docuemnt [here][Docs].

## ENV

KrakenD needs some environment vairables to work. In each section I'll discuss how to set environment variables.

### Docker Compose

In in the `environment` section set following variables:

```docker-comose
...
environment:
    - PORT=<port>
    - FC_ENABLE=1
    - FC_SETTINGS=/etc/krakend/setting
    - FC_PARTIALS=/etc/krakend/partials
    - FC_OUT=/var/out.json
    - NODE_APP_HOST=<Node App url>
    - AI_DB_HOST=<ai db gateway url>
    - ALERT_APP_HOST=<alert service url>
    - CRM_APP_HOST=<crm automation service url>
...
```

> NOTE 1: To see how krakenD works with multiple config files, see [flexible config][Flexible-Config].

> NOTE 2: If your compose file is in another path instead of root, you have to change `FC_SETTINGS`, `FC_PARTIALS`.

## Validate Configuration File

To check and validate the configuration file run following command:

```
krakend check --config <config-path>
```

> NOTE: If you use [flexible config][Flexible-Config] approach, you must give the path of `FC_OUT` that you've set in the environment variables.





[Docs]: https://www.krakend.io/docs
[Flexible-Config]: https://www.krakend.io/docs/configuration/flexible-config/
