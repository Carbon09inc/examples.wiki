![http://Carbon09.com](http://carbon09.com/img/Carbon9Concepts-03.jpg)
# Why Carbon09?
New ecosystems require a fundamental element, or an event that triggers something like a Cambrian Explosion of innovation and change. We anticipate this event will select micro services. Carbon9 is the buiding block of this fintech ecosystem as it moves from compiled code living on servers to Cloud code that elastically processes trillions of events per day. We anticipate a marketplace of streaming data, Lambda function. To get things started we're building a library of quant functions, display functions, stream aggregation, and utilities to enable developers to read and transform market data feeds and access a common library of well understood quant functions for calculating fixed income and derivatives risk. The application will have a UX and APIs for visualizing and managing streaming data, reference data, meta data, and application data.



We're seeding a marketplace with the AWS Lambda function library of quant functions and utilities to enable developers to read and transform market data feeds and access a common library of well understood quant functions for calculating fixed income and derivatives risk.

***

## In the News
[Developing AWS Lambda Functions for Analyzing Market Data](https://aws.amazon.com/blogs/aws/aws-week-in-review-march-2-2015/)
_Jeff Barr featured a post obliquely related to this project on [AWS Week in Review – March 2, 2015]_

## Resources
### AWS Lambda
[A Zero-Administration Amazon Redshift Database Loader]
(http://blogs.aws.amazon.com/bigdata/post/Tx24VJ6XF1JVJAA/A-Zero-Administration-Amazon-Redshift-Database-Loader)

### Kinesis
[Amazon Kinesis Propagation Delay Reduction, March 3 2015]
(http://aws.amazon.com/about-aws/whats-new/2015/03/amazon-kinesis-propagation-delay-reduction/)
AWS Lambda Walkthrough 4: Processing Events from an Amazon Kinesis Stream (Using the AWS CLI)
(http://docs.aws.amazon.com/lambda/latest/dg/walkthrough-kinesis-events-adminuser.html)

### Market Data Ingestion
_Data likely will arrive as messages targeted to SQS queues_
[Using JMS with Amazon SQS]
(http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/jmsclient.html)

### Kinesis Firehose
[Link](https://aws.amazon.com/kinesis/firehose/)
###Why Kinesis Firehose?
Kinesis Firehose manages the scaling of shards dynamically. Kinesis Firehose also provides an agent that can capture UNIX file streams. Such an approach may integrate well with Exchanges and other data providers as it doesn't require a new interface and may be a part of how these applications already stream data. Kinesis Firehose streams data into Amazon RedShift or S3. RedShift may be a good fit to calculate Window functions, such as retrieving a value for VWAP, provided the result can be cached for even a small period of time. S3 objects trigger events that result in push notifications to AWS Lambda, notifications delivered to multiple subscribers such as SQS queues, or S3 object creation upload can trigger sending and delivering a one-to-one SQS message.

### Why JMS?
SQS presents a highly durable, available message store, and buffer for messages. Market Data Providers routinely provide feeds via JMS. And many of the inbound orders routed through the exchanges arrive as MQ/JMS messages. As AWS manages the SMS infrastructure, we're asking for the data in the form of JMS messages written to our input queue. Likely Market Data Ingestion will be Via JMS Messages. SQS messages could be retrieved, assigned a partition key, sorted, and written to a secondary buffer such as Kinesis, and processed by an AWS Lambda function.


# Reference
* [It’s Game Over in the Cloud: Some Shocking Ideas About AWS Lambda]
(http://bronzedrum.com/2015/02/its-game-over-in-the-cloud-some-shocking-ideas-about-aws-lambda/)
* [Developing AWS Lambda Functions for Analyzing Market Data](http://www.bronzedrum.com/2015/02/developing-aws-lambda-functions-for-analyzing-market-data/)
* [Kappa InfoQ](http://www.infoq.com/news/2015/01/kappa-lambda)
* [Kappa Github](https://github.com/garnaat/kappa)
