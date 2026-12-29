# users

k8s setup for an app composed of:

- **postgres**: postgres DB
- **[api-list](https://github.com/henryvanner/api-list)**: api for listing users
- **[api-register](https://github.com/henryvanner/api-register)**: api for registering users
- **frontend**: the webapp with a form for registering/listing users

## deployment strategies

`blue/green` and `canary` deployment can be demoed.

look for:

- 08b-frontend-html-configmap-green.yaml
- 08b-frontend-html-configmap-canary.yaml
- 09-frontend-deployment-green.yaml
- 09-frontend-deployment-canary.yaml
- 10-frontend-service-canary.yaml
