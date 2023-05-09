# Basic API/Product
## Create and stage
```yaml
apiVersion: apiconnect.ibm.com/v1beta1
kind: API
metadata:
  name: bookshop
spec:
  definition:
    external:
      url: >-
        https://raw.githubusercontent.com/IBM/cp4i-deployment-samples/main/TestgenBookshopAPI/bookshop-v1.0.yaml
---
apiVersion: apiconnect.ibm.com/v1beta1
kind: Product
metadata:
  name: bookshop
spec:
  state: Staged
  migrateSubscriptions: true
  definition:
    product: 1.0.0
    info:
      title: Bookshop
      name: bookshop
      version: '1.0'
    plans:
      default-plan:
        rate-limits:
          default:
            value: 100/1hour
        title: Default Plan
        description: Default Plan
        approval: false
  apis:
    apis:
    - name: bookshop
  share:
    apim:
      credentialsSecret: apim-credentials
      providerOrg: main-demo
      catalog: main-demo-catalog
```
## Publish
```sh
oc patch product bookshop --type=merge --patch '{"spec": {"state":"Published"}}'
```
## Create a subscription
```sh
/Users/danielpink/Documents/git/IBM/cp4i-deployment-samples/products/bash/apic-subscribe.sh -n dan -p bookshop
```
## Update the version
```sh
oc patch product bookshop --type=merge --patch '{"spec": {"definition":{"info":{"version":"1.1"}}}}'
```
## Disable subscription migration and update version
```sh
oc patch product bookshop --type=merge --patch '{"spec": {"migrateSubscriptions":false}}'
oc patch product bookshop --type=merge --patch '{"spec": {"definition":{"info":{"version":"1.2"}}}}'
```
## Retire
```sh
oc patch product bookshop --type=merge --patch '{"spec": {"state":"Retired"}}'
```
## Delete
```sh
oc delete product bookshop
```


# Publish API from IntegrationRuntime
## Create IntegrationRuntime
This IntegrationServer runs 2 REST APIs. It has routes disabled, so can only be accessed within the same cluster via the service. It also uses https and basic authentication.
```yaml
apiVersion: appconnect.ibm.com/v1beta1
kind: IntegrationRuntime
metadata:
  name: demo
spec:
  barURL:
  - https://github.com/DanRoseus/cp4i-examples/blob/main/bars/test-1.bar?raw=true
  - https://github.com/DanRoseus/cp4i-examples/blob/main/bars/test-2.bar?raw=true
  configurations:
  - barauth-empty
  license:
    accept: true
    license: L-APEH-CJUCNR
    use: CloudPakForIntegrationProduction
  version: "12.0"
  routes:
    disabled: true
  forceFlowsHTTPS:
    enabled: true
  forceFlowBasicAuth:
    enabled: true
```

## Create product publishing all apis
```yaml
apiVersion: apiconnect.ibm.com/v1beta1
kind: Product
metadata:
  name: demo
spec:
  state: Published
  definition:
    product: 1.0.0
    info:
      title: Demo
      name: demo
      version: '1.0'
    plans:
      default-plan:
        rate-limits:
          default:
            value: 100/1hour
        title: Default Plan
        description: Default Plan
        approval: false
  apis:
    integrationRuntimes:
    - name: demo
  share:
    apim:
      credentialsSecret: apim-credentials
      providerOrg: main-demo
      catalog: main-demo-catalog
```

## Only publish one of the apis
```yaml
apiVersion: apiconnect.ibm.com/v1beta1
kind: Product
metadata:
  name: demo
spec:
  state: Published
  definition:
    product: 1.0.0
    info:
      title: Demo
      name: demo
      version: '1.0'
    plans:
      default-plan:
        rate-limits:
          default:
            value: 100/1hour
        title: Default Plan
        description: Default Plan
        approval: false
  apis:
    integrationRuntimes:
    - name: demo
      restApis:
      - name: test-1
  share:
    apim:
      credentialsSecret: apim-credentials
      providerOrg: main-demo
      catalog: main-demo-catalog
```

## Mix getting from API and IntegrationRuntime
```yaml
apiVersion: apiconnect.ibm.com/v1beta1
kind: Product
metadata:
  name: demo
spec:
  state: Published
  definition:
    product: 1.0.0
    info:
      title: Demo
      name: demo
      version: '1.0'
    plans:
      default-plan:
        rate-limits:
          default:
            value: 100/1hour
        title: Default Plan
        description: Default Plan
        approval: false
  apis:
    apis:
    - name: bookshop
    integrationRuntimes:
    - name: demo
      restApis:
      - name: test-1
      - name: test-2
  share:
    apim:
      credentialsSecret: apim-credentials
      providerOrg: main-demo
      catalog: main-demo-catalog
```

## Advanced
- Migration of subscriptions
- Changing product name/version
- Changing product/api yamls
- Changing catalog/providerOrg
- Sharing the API to APIC
- API properties/metadata
- Approvals turned on
- Support for spaces
- Support for production mode
- Error handling, I.e.:
  - Missing secret for the APIM credentials
  - Cannot connect to APIM (Wrong base url, non-existent provider org/catalog, invalid credentials, credentials not authorized for actions)
  - Draft API or Product already exists
  - IntegrationRuntime doesn't exist
  - Cannot connect to IntegrationRuntime's admin REST API
  - Named REST API doesn't exist in the IntegrationRuntime
