Requires Maven to build. This is an Eclipse project and you can import this git directly into an Eclipse project.

Before building the deployable package, you need first configure all the parameters properly in n the 'src/main/webapp/WEB-INF/web.xml' file for anything but the EXT branch. <br />
The parameters are mostly self explanatory. Note that parameter 'page' is the tag to the element contains page number in the SOAP request and parameter 'totalPages' is the tag to the element contains total number of pages in the SOAP response.

You also need to place a XSLT file in an appropriate location, even for the EXT branch.<br />

The Amazon Java SDK will utilize [the Default Credential Provider Chain](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html).<br />

After the conguration, executing 'mvn clean install' command will generate a .war deployable file in the target folder.