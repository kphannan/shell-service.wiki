
# Partner Services

```mermaid
classDiagram
    class PartnerServices {
        -channelId
        -applicationId
        -serviceLookup Map~Name,ServiceInfo~
        -soapServiceLookup Map~Name,ServiceInfo~
        +getServiceInfo( name )
        +getSoapServiceInfo( name )
    }

    class ServiceInfo {
        -name
        -host
        -port
        -path
        +getUri()
    }

    class CertificateInfo {
        -keystoreFilename
        -username
        -password
    }

    class ClientPolicy {
        -connectTimeout
        -maxRetries
        -timeout
        -maxElapsedTime
        -useAsyncStrategy
    }


    PartnerServices o-- "*" ServiceInfo : services
    PartnerServices o-- "*" ServiceInfo : soapServices
    ServiceInfo o-- "0..1" CertificateInfo : certificate
    ServiceInfo o-- "0..1" ClientPolicy : policy

```

## ServiceInfo

Service endpoint configuration.

- `channelId`
- `applicationId`
  - the name of this service
    - used for service call tracing

An application may get service information with the `getService( name )` where `name` is the name specified in the application.yaml or property map.

Example using a Rest Template invoking a POST method on a dependent service.

```java
ServiceInfo service = PartnerServices.getgetService( "service2" );

ResponseEntity<Foo> response = restTemplate.postForObject( service.getUri(), request, Foo.class );
```

Example utilizing the optional timeout defined by the optional `ClientPolicy`.

```java
private ClientHttpRequestFactory getClientHttpRequestFactory( final PartnerService partner )
{
    HttpClientBuilder builder = HttpClientBuilder.create();
    ClientPolicy policy = partner.getClientPolicy();

    if ( null != policy )
    {
        int timeout = policy.getTimeout();
        RequestConfig config = RequestConfig.custom()
                                    .setConnectTimeout( timeout )
                                    .setConnectionRequestTimeout( timeout )
                                    .setSocketTimeout( timeout )
                                    .build();
        builder.setDefaultRequestConfig( config );
    }

    return new HttpComponentsClientHttpRequestFactory( builder.build() );
}
```

## CertificateInfo

Security configuration which is associated with a specific partner endpoint.

- `keystoreFilename`
  - filename of the keystore which holds a security certificate.
- `username`
  - username for the keystore.
  - Should be stored in a secure vault, not as text in the configuration file.
- `password`
  - password for the keystore
  - Should be stored in a secure vault, not as text in the configuration file.

## ClientPolicy

- `connectTimeout`
  - maximum time in milliseconds to wait for a connection to the service
- `maxRetries`
  - total number of allowed retries before responding with a failure
- `timeout`
  - time in milliseconds to wait for a response once the service has been invoked
- `maxElapsedTime`
  - maximum time in milliseconds to wait for a service call.  This should be at least `connectTimeout + maxRetries * timeout`
- `useAsyncStrategy`
  - when true, the service is invoked asynchronously.

## Sample configuration file

Sample from a `application.yaml` file.  An equivalent is possible with OpenShift property map or a SpringBoot config server.

```yaml
### --- Partner service configuration
partner-services:

  # Definitions of REST based partner services
  services:
    # Definition of service named 'service1'
    - name: service1
      host: host1.some.domain
      path: base/path/without/leading/slash
      # health-endpoint: /health

    # Service named 'service2', includes security configuration
    - name: service2
      host: host2.some.domain
      certificate:
        keystoreFilename: foo.jks
        username: keyUser
        password: keyPass

    - name: service3
      host: host3.some.domain

  # Definitions of SOAP based partner services
  soapServices:
    - name: soapService1
      host: host1.some.domain
      # health-endpoint: /health

    - name: soapService2
      host: host2.some.domain
      port: 1234
      path: /base/path
      clientPolicy:
        connectTimeout: 100
        maxRetries: 5
        timeout: 200
        maxElapsedTime: 900
        useAsyncStrategy: false
```

The configuration above results in the following service endpoints
- service1
  - `http://host1.some.domain/base/path/without/leading/slash`
- service2
  - `https://host2.some.domain`
- service3
  - `http://host3.some.domain`
- soapService1
  - `http://host1.some.domain`
- soapService2
  - `http://host2.some.domain:1234/base/path`

