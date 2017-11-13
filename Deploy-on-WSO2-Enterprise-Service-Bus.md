1. In WSO2 ESB management console find the 'Features' page in the 'Configuration' tab
![screenshot1](/a4840639/PaginationProxyServlet/wiki/images/ss1.png)
2. Add a remote repository: 'http://product-dist.wso2.com/p2/carbon/releases/wilkes/'
![screenshot2-1](/a4840639/PaginationProxyServlet/wiki/images/ss2-1.png)
![screenshot2](/a4840639/PaginationProxyServlet/wiki/images/ss2.png)
3. Search for 'webapp' in the available features tab
![screenshot3](/a4840639/PaginationProxyServlet/wiki/images/ss3.png)
4. Install 'Webapp Application Deployer' and 'Webapp Management', this may take a while
![screenshot4](/a4840639/PaginationProxyServlet/wiki/images/ss4.png)
5. Once the installation complete, you are asked to restart the ESB. Once restarted, you should be able to deploy .war web apps
![screenshot5](/a4840639/PaginationProxyServlet/wiki/images/ss5.png)