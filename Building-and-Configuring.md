Requires Maven.

Before building the deployable package, you need first configure all the parameters properly in n the 'src/main/webapp/WEB-INF/web.xml' file for anything but the EXT branch. <br />
You also need to place a XSLT file in an appropriate location, even for the EXT branch.<br />
Note that the Amazon Java SDK will utilize [the Default Credential Provider Chain](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html) expect for the EXT branch.<br />

After the conguration, executing 'mvn clean install' command will generate a .war deployable file in the target folder.