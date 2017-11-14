```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:paginlation="">
  <soapenv:Header/>
  <soapenv:Body>
    <paginlation:ProxyReuqst>
      <paginlation:Endpoint>Endpoint</paginlation:Endpoint>
      <paginlation:Page>XML tag to the page number element</paginlation:Page>
      <paginlation:TotalPages>XML tag to the total number of pages element</paginlation:TotalPages>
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