Currently, there are five active branches:

master branch: it will concatinate files locally and it respects page order.

MT2 branch: also concatinates locally. However, instead of buffering all the separate pages to local disk, it directly appends the transformed data and it does not respect page order.

Firehose branch: instead of concatingnating locally, it utilizes Amazon Firehose delivery stream for concatinating. It does repspect page order.

Firehose_MT branch: multi-threading version of Firehose branch, does not respect page order.

EXT branch: based on master branch. Instead of loading configuration from the configuration file, it loads configuration from the SOAP request.

Limitations on Firehose:

Minimum delivery interval of 60s and maximum interval of 900s. It means there will be a delay of at least 60s if we assume the data delivery takes no time and the stream size limit is not reached. On the other hand, if data delivery takes more than 900s then the result will end up with more than one file in the S3 destination. In addition, this interval must be set when the delivery stream is created.

Maximum stream size of 128MB. If we put more than 128MB of data within the above mentioned delivery interval then once the size limit is reached, the data in the stream will be immediately and the rest will end up become another file in the S3 destination.

Creating a Firehose delivery stream sometimes takes very long time (as long as probably 2 minutes). However, it is possible to re-use a delivery if no two sessions will be running at the same time at all, otherwise data from the two sessions will be mixed up.

You may have at most 20 delivery streams at the same time.