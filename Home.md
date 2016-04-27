
This is a fork of ZK bootstrap theme demo from [here](https://github.com/zkoss-demo/zk-bootstrap) for me to play around with using Bootstrap theme in ZK. [This is](https://www.zkoss.org/zk-bootstrap/) what the demo looks like when running.

The following issues are fixed:
* pom.xml  
  - 'mvn clean install' doesn't work
  - upgrade jetty version to latest(at time of writing this) and comment out a lot of junk
  - build now creates war file instead of jar
* Moved /src/test/webapp to /src/main
* web.xml: 
  - changed servlet api from 2.5 to 3.0, else running 'mvn jetty:run' will have error: 

      `java.lang.IllegalStateException: Multiple servlets map to path: /zkau/* ..`


***


Using bootstrap with ZK sounds exciting till I found out it requires the use of maven plugin zkmax which is actually not free and is part of ZK EE(Commercial licence required). See https://www.zkoss.org/whyzk/Features. So if you may want to look else where if wanting to build an Open Source project using ZK-Bootstrap theme....

But to give them credit, ZK did make using Bootstrap theme a breeze and nothing wrong with paying for ZK EE license if your software is commercial.
