~~~mermaid
graph TD

    subgraph terminology-services[Terminology Services]
      OLS
      OntoPortal
      Skosmos
      JSKOS-API
      ...
    end

    OLS --> api-gateway
    OntoPortal --> api-gateway
    Skosmos --> api-gateway
    JSKOS-API --> api-gateway
    
    terminology-services --> api-gateway
    api-gateway[API Gateway<br>**Server**]
    api-gateway -- MOD API --> tss
    tss[Terminology Service Suice<br>**React Library**]

    OLS --> cocoda-sdk
    OntoPortal --> cocoda-sdk
    Skosmos --> cocoda-sdk
    JSKOS-API --> cocoda-sdk
    ... --> cocoda-sdk
    cocoda-sdk[cocoda-sdk<br>**JS Library**]

    cocoda-sdk -. JSKOS.-> jskos-vue
    jskos-vue[jskos-vue<br>**Vue Library**]
~~~

## References

* [MOD API](https://github.com/FAIR-IMPACT/MOD-API)
* [Terminology Service Suite](https://github.com/ts4nfdi/terminology-service-suite)
* [JSKOS API](https://github.com/gbv/jskos-server#api)
* [cocoda-sdk](https://github.com/gbv/cocoda-sdk/)