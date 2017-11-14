```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:paginlation="">
  <soapenv:Header/>
  <soapenv:Body>
    <paginlation:ProxyReuqst>
      <paginlation:Endpoint>Endpoint</paginlation:Endpoint>
      <paginlation:Page>Page number element tag</paginlation:Page>
      <paginlation:TotalPages>Total number of pages element tag </paginlation:TotalPages>
      <paginlation:XSLT>Resource URI to the pre-included XSLT file</paginlation:XSLT>
      <paginlation:BucketName>S3 bucket name</paginlation:BucketName>
      <paginlation:S3RegionName>S3 region</paginlation:S3RegionName>
      <!--Optional: Fall back to default AWS credential chain if not set-->
      <paginlation:AWSKey>AWS key</paginlation:AWSKey>
      <!--Optional: Fall back to default AWS credential chain if not set-->
      <paginlation:AWSSecret>AWS secret</paginlation:AWSSecret>
      <paginlation:Request>
        <soapenv:Envelope>
          Original Request
        </soapenv:Envelope>
      </paginlation:Request>
    </paginlation:ProxyReuqst>
  </soapenv:Body>
</soapenv:Envelope>
```