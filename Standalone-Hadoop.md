[Hadoop](http://apache.hadoop.org) is the widely-known open-source implementation of the [MapReduce](http://static.googleusercontent.com/media/research.google.com/es/us/archive/mapreduce-osdi04.pdf) programming model. Hadoop and MapReduce are generally not a good fit for graph algorithms, but they're so common it's worth knowing how graph algorithms work in them.

This page describes setting up Hadoop in its standalone, single-node mode. Setting up Hadoop and HDFS on a cluster are out of scope. Setting up a single-node "pseudo-distributed" hadoop is best done using Docker as described here: [[https://registry.hub.docker.com/u/sequenceiq/hadoop-docker]].

## Prerequisites
You need a reasonably modern version of Java. Advice is [here](http://wiki.apache.org/hadoop/HadoopJavaVersions). Make sure the ```JAVA_HOME``` environment variable is set appropriately for your Java installation. Usually you can find the version in /usr/lib/jvm/ directory.

## Getting Hadoop
Go to [[http://hadoop.apache.org/releases.html]] and download the latest stable version. When this was written, that was version 2.4.1. You need only the ~132MB binary file named something like ```hadoop-2.4.1.tar.gz```, not the source file. Untar this somewhere with a command like ```tar xzvf hadoop-2.4.1-src.tar.gz```.

## Configuring Hadoop
No configuration is necessary for standalone mode. Set the environment variable ```HADOOP_PREFIX``` to the toplevel directory created by untarring the distribution.

## Making sure it works
Change to the directory ```$HADOOP_PREFIX``` and say ```bin/hadoop version```. You should see version info.

To run a word count example, run a command like ```$HADOOP_PREFIX/bin/hadoop jar $HADOOP_PREFIX/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.4.1.jar wordcount <input> <output>```, where ```<input>``` is a text file or a directory containing text files, and ```<output>``` is the name of a directory that will be created to hold the output. The output directory must not exist before running the command or you will get an error.

## Building and your own Hadoop code
The main thing you need to do is make sure you have all the appropriate Hadoop jar files on your classpath; fortunately Hadoop can automate this process. If you use the Bash shell, you can build your code with a command like this:
```javac -cp $( $HADOOP_PREFIX/bin/hadoop classpath ) -Xlint WordCount.java```. This will generate the class files for your project.

Then you must put the class files in a jar file to pass to Hadoop. First, if you included a package declaration in your source, arrange the class files in a directory tree that matches the package hierarchy. Then create the jar file. If you used a package declaration, run a command like ```jar -cvf WordCount.jar <toplevel>``` where ```<toplevel>``` is the top of your package directory hierarchy. If not, go the directory containing your class files and run a command like ```jar -cvf WordCount.jar *class```.

## Running your Hadoop code
Now that you have a jar file, you may run it. Use a command like ```$HADOOP_PREFIX/bin/hadoop jar WordCount.jar <package>.WordCount <argument>```. Omit ```<package>``` if you didn't add one.

## Configuring Eclipse
I believe there are better ways to do this, but here's a simple one. Run ```$HADOOP_PREFIX/bin/hadoop classpath```, and for each directory listed there, add all the jar files in that directory as "External JARs" in the Eclipse project build settings under the "Libraries" tab. That should allow you to write code using autocomplete and to export jar files (File->Export...->Java->JAR file) to be run from the command line.

You may also run your code directly in Eclipse in standalone mode. Go to Run->Run Configurations... and create a new "Java Application" run configuration. On the "Main" tab, make sure the main class is set to your toplevel class, and on the "Arguments" tab add your command-line arguments to the "Program arguments" box. Then you can choose Run->Run As->Java Application and select the run configuration you just created. Your code should run.


## Troubleshooting

* With large dataset sizes, we were seeing failures in the InMemoryMerger that came from this exception:

```
org.apache.hadoop.util.DiskChecker$DiskErrorException:
   Could not find any valid local directory for output/map_38.out
```

The problem turned out to be that Hadoop was storing temporary files in ```/tmp```, which was on a relatively small filesystem. We set ```hadoop.tmp.dir``` to point to a different filesystem in ```$HADOOP_HOME/etc/hadoop/core-site.xml``` and the problem was solved.

* Out of memory errors, or GC overhead limit reached errors: the JVM is running out of memory. Add an ```-Xmx``` clause to this line in ```$HADOOP_HOME/etc/hadoop/hadoop-env.sh``` like the following (for 64GB max heap size):

```
export HADOOP_CLIENT_OPTS="-Xmx64g $HADOOP_CLIENT_OPTS"
```