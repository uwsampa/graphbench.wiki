# [Giraph](http://giraph.apache.org/)

These instructions will help you set up a version of [Giraph](http://giraph.apache.org/) that works with recent versions of Hadoop. At the time this was written, the most recent Giraph release (1.0.0) doesn't support the most recent release of Hadoop (2.4.1), so we use the Giraph development trunk.

## Prerequisites
You must have the following installed to build and use Giraph:
* Java 1.6 or later
* Maven 3 or later
* A supported version of Hadoop, as described [here](http://giraph.apache.org/build.html). These instructions assume you are using the SequenceIO Docker

## Step 1: Get the Giraph source

```bash
git clone https://git-wip-us.apache.org/repos/asf/giraph.git
```

## Step 2: Build Giraph for our Hadoop version
Change into the ```giraph``` directory and run this command:
```bash
mvn -Phadoop_yarn -Dhadoop.version=2.4.1 package -DskipTests
```

## Step 3: 