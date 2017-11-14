Welcome to the PaginationProxyServlet wiki!

This is Java proxy web service with the following workflow:
1. Receive a SOAP request which can be paginated
2. Forward the request to an external endpoint
3. Automatically iterating through all the available pages and getting all the responses from the external endpoint
4. Transforming all the responses with XSLT, then appending all the transformed responses together
5. Push the appended file to Amazon S3

A SOAP request which can be paginated means there is an element contains the requested page number in the SOAP request and another element contains the total number of pages in the SOAP response. 

Note that for the EXT branch, it will try to look for total number of pages in the request first. If the total number of pages is not found in the request then it will try to find it from the response.