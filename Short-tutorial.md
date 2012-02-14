This short tutorial quickly guides you through the most important aspects of Dumbo. 

# "Prerequisites":#prerequisites
# "Simple example: Counting IPs":#simple_example_counting_ips
# "Mapper and reducer classes":#mapper_and_reducer_classes
# "Jobs and runners":#jobs_and_runners
# "Programs and starters":#programs_and_starters
# "Input formats":#input_formats
# "Eggs and jars":#eggs_and_jars
# "Further reading":#further_reading

<a name=prerequisites></a>

h2. Prerequisites

p. In the remainder of this tutorial, it is assumed that you successfully completed all installation steps described in [[Building and installing]]. This tutorial also requires you to already be (a bit) familiar with "MapReduce":http://en.wikipedia.org/wiki/MapReduce, since the goal is to explain Dumbo, not MapReduce. 

<a name=simple_example_counting_ips></a>

h2. Simple example: Counting IPs

p. Suppose that you want to generate a top five of the IPs that occur most frequently in a given "Apache access log file":http://httpd.apache.org/docs/1.3/logs.html#common <i>access.log</i>. In UNIX, this can be done as follows:

bc.. $ cut -d ' ' -f 1 access.log | sort | uniq -c | sort -nr | head -n 5

p. The following Dumbo program <i>ipcount.py</i> provides an alternatives solution:

bc.. def mapper(key, value):
    yield value.split(" ")[0], 1

def reducer(key, values):
    yield key, sum(values)

if __name__ == "__main__":
    import dumbo
    dumbo.run(mapper, reducer, combiner=reducer)

p. When you run this program by executing the commands

bc.. $ dumbo start ipcount.py -input access.log -output ipcounts
$ dumbo cat ipcounts | sort -k2,2nr | head -n 5 

p. you actually do something very similar to the UNIX command given above. The mapper and reducer run as separate UNIX processes, and the output from the mapper process is piped through <i>sort</i> before it goes to the reducer process. However, by adding the <i>-hadoop</i> option, this Dumbo program can be run on a whole "Hadoop":http://hadoop.apache.org/core cluster instead of a single UNIX machine, which allows you to generate the top 5 for gigabytes or even terabytes of weblogs. For instance, if Hadoop is installed in <i>/usr/local/hadoop</i> on the machine from which you run your jobs, and your weblogs are put in directories of the form <i>weblogs/&lt;year&gt;/&lt;month&gt;/&lt;day&gt;/</i> on the "HDFS":http://hadoop.apache.org/core/docs/current/hdfs_design.html, then you can generate the top 5 for December 2008 as follows:

bc.. $ dumbo start ipcount.py -hadoop /usr/local/hadoop -input weblogs/2008/12/* -output ipcounts
$ dumbo cat ipcounts/part* -hadoop /usr/local/hadoop | sort -k2,2nr | head -n 5 

p. When your Hadoop cluster is large enough, this will still work if your website gets millions of page views every day, whereas the corresponding UNIX command would probably not be able to get the job done when the log files are this big.

<a name=mapper_and_reducer_classes></a>

h2. Mapper and reducer classes

p. When you generate the list of the 5 most frequently occuring IPs, you might want to exclude certain IPs. Hence, it might be useful to extend the program above such that it reads a file <i>excludes.txt</i> consisting of IPs that need to be ignored:

bc.. $ head -n 3 excludes.txt
127.0.0.1
72.14.247.99
209.85.171.99

p. The following Dumbo program is such an extension of the previous program:

bc.. class Mapper:
    def __init__(self):
        file = open("excludes.txt", "r")
        self.excludes = set(line.strip() for line in file)
        file.close()
    def __call__(self, key, value):
        ip = value.split(" ")[0]
        if not ip in self.excludes:
            yield ip, 1

def reducer(key, values):
    yield key, sum(values)

if __name__ == "__main__":
    import dumbo
    dumbo.run(Mapper, reducer, combiner=reducer)

p. The main difference between this program and the previous one is that the mapper is a class in this case. Since an instance of this class is created just before the mapping is started, you can use the constructor for initializations like, e.g., reading a file. When running this program, you need to make sure that the file <i>excludes.txt</i> is put in the working directory on each cluster node. This can be done with the <i>-file</i> option:

bc.. $ dumbo start ipcount.py -hadoop /usr/local/hadoop -input weblogs/2008/12/* \
-output ipcounts -file excludes.txt

p. When the excludes file is very big, it would probably be better to use the <i>-cacheFile</i> option instead, but for small enough files <i>-file</i> is more convenient. You can find more info about <i>-cacheFile</i> (and several other useful options) in [[Running programs]].

p. As you probably expected already, reducers and combiners can be classes as well. There is no example that illustrates this in this tutorial though, since the mechanism is completely analogous (and people tend to dislike reading lengthy tutorials).

<a name=jobs_and_runners></a>

h2. Jobs and runners

p. Now, suppose that you want to find out for which IPs the daily counts are most often higher than a given number. The following Dumbo program <i>dailycount.py</i> can be used to generate this information:

bc.. class DailyMapper:
    def __init__(self):
        file = open("excludes.txt","r")
        self.excludes = set(line.strip() for line in file)
        file.close()
    def __call__(self, key, value):
        parts = value.split(" ")
        ip, date = parts[0], parts[3][1:].split(":")[0]
        if not ip in self.excludes:
            yield (ip, date), 1

def FilterMapper:
    def __init__(self):
        import os
        self.mincount = int(self.params["mincount"])
    def __call__(self, key, value):
        ip, date = key
        if value >= self.mincount:
            yield ip, 1

def reducer(key, values):
    yield key, sum(values)

if __name__ == "__main__":
    import dumbo
    job = dumbo.Job()
    job.additer(DailyMapper, reducer, combiner=reducer)
    job.additer(FilterMapper, reducer, combiner=reducer)
    job.run()

p. Running this program can be done as follows:

bc.. $ dumbo start dailycount.py -hadoop /usr/local/hadoop -input weblogs/2008/12/* \
-output ipcounts -file excludes.txt -param mincount=100

p. This example program illustrates how parameters can be be passed to Dumbo programs by means of the <a href="http://dumbotics.com/2009/02/26/mapper-and-reducer-classes/"><i>-param</i> option</a>, but even more interesting is that it consists of two MapReduce iterations. As shown by this program, a <i>Job</i> object can be used to register multiple iterations.

p. Note that you can also write

bc.. def runner(job):
    job.additer(DailyMapper, reducer, combiner=reducer)
    job.additer(FilterMapper, reducer, combiner=reducer)

if __name__ == "__main__":
    import dumbo
    dumbo.main(runner)

p. instead of

bc.. if __name__ == "__main__":
    import dumbo
    job = dumbo.Job()
    job.additer(DailyMapper, reducer, combiner=reducer)
    job.additer(FilterMapper, reducer, combiner=reducer)
    job.run()

p. On its own this might not make much of a difference, but using a runner does have an important advantage, namely, that you can also use a starter then.

<a name="programs_and_starters"></a>

h2. Programs and starters

p. Starters are similar to runners, but instead of running a job they start a program. Less abstractly, a starter can simplify the start commands quite a lot. For instance, by adding the code

bc.. def starter(program):
    year = program.delopt("year")
    if not year:
        # an alternative (and probably better) way to
        # bail out is to raise dumbo.Error(msg)
        return "'year' not specified"

    month = program.delopt("month")
    if not month: return "'month' not specified"
    if len(month) == 1:
        month = "0" + month

    mincount = program.delopt("mincount")
    if not mincount:
        mincount = "100"

    program.addopt("input", "weblogs/%s/%s/*" % (year, month))
    program.addopt("param", "mincount=" + mincount)
    program.addopt("file", "excludes.txt")

if __name__ == "__main__":
    import dumbo
    dumbo.main(runner, starter)

p. to the example above, it can be started as follows:

bc.. $ dumbo start dailycount.py -hadoop /usr/local/hadoop -year 2008 -month 12 -output ipcounts

p. It can then also still be started without executing the starter by adding the option <i>-starter no</i>:

bc. $ dumbo start dailycount.py -hadoop /usr/local/hadoop -input weblogs/2008/12/* \
-output ipcounts -file excludes.txt -param mincount=100 -starter no

<a name=input_formats></a>

h2. Input formats

p. So far we have always taken text files as input, but Dumbo can deal with other file formats too. The <i>-inputformat</i> option allows you to specify the format of the input files. Possible values are:

* <i>text</i>: text files
* <i>sequencefile</i>: "sequence files":http://hadoop.apache.org/core/docs/r0.18.2/api/org/apache/hadoop/io/SequenceFile.html
* <i>auto</i>: decide between <i>text</i> and <i>sequencefile</i> based on the file header (this is the default value)
* <i>&lt;name_of_java_class&gt;</i>: use a custom "InputFormat":http://hadoop.apache.org/core/docs/r0.18.2/api/org/apache/hadoop/mapred/InputFormat.html (this is rarely needed)

p. Since <i>auto</i> is the default value, it usually is not necessary to use the <i>-inputformat</i> option, but it is more safe to do so anyway because <i>auto</i> could be mislead when the first bytes of a text file happen to correspond to the sequence file header (which is very unlikely but possible nevertheless). 

p. In case of text files, each input value is a string that corresponds to one line of the file and the keys are the offsets of the lines in the files (as Python integers). For sequence files, however, the type of the keys and values can differ from file to file. Most common "writables":http://hadoop.apache.org/core/docs/r0.18.2/api/org/apache/hadoop/io/Writable.html are converted to suitable Python types, and the remaining writables are converted to a string by means of their <i>toString()</i> method. "Hadoop records":http://hadoop.apache.org/core/docs/r0.18.2/api/org/apache/hadoop/io/Writable.html are converted to lists consisting of the values of their attributes.

p. Another possible value for the <i>-inputformat</i> option is <i>code</i>. This value was added for dealing with the files outputted by Dumbo, but since the output files on Hadoop really are sequence files containing "CodeWritable":http://github.com/klbostee/dumbo/tree/master/src/java/org/apache/hadoop/dumbo/CodeWritable.java objects, <i>sequencefile</i> and hence also <i>auto</i> work for these files as well. For local runs, however, it is necessary to use the option <i>-inputformat code</i> when you want to take output files as input, since Dumbo programs that run locally cannot deal with sequence files (and therefore their output is stored in special text files instead of sequence files). To print a file on the HDFS as a code file for local processing, you can use <i>dumbo cat</i> with the option <i>-ascode yes</i>.

<a name=eggs_and_jars></a>

h2. Eggs and jars

p. Python modules contained in "eggs":http://peak.telecommunity.com/DevCenter/PythonEggs can be used in Dumbo programs by adding <i>-libegg &lt;path_to_egg&gt;</i> options. Similarly, jars can used by adding <i>-libjar &lt;path_to_jar&gt;</i> options. A common use case for this is when the input consists of sequence files that contain custom Hadoop records. In order to be able to read such input, the classes for the records need to be put on the classpath, and adding a <i>-libjar</i> for the jar(s) that contain(s) these classes is a possible way of doing this.

<a name=further_reading></a>

h2. Further reading

* Chapter 8 of "this":http://users.ugent.be/~klbostee/thesis.pdf dissertation
* "Dumbo on Cloudera's distribution":http://dumbotics.com/2009/05/31/dumbo-on-clouderas-distribution/
* "Joining abstraction":http://dumbotics.com/2009/05/15/hiding-join-keys/
* "The @opt decorator":http://dumbotics.com/2009/05/13/the-opt-decorator/
* "Integration with Java code":http://dumbotics.com/2009/06/16/integration-with-java-code/
* "Consuming Dumbo output with Pig":http://dumbotics.com/2010/02/05/consuming-dumbo-output-with-pig/
* "Job dependencies as DAGs (directed acyclic graphs)":https://github.com/klbostee/dumbo/issues/18#issuecomment-603029
* Other posts on "Dumbotics":http://dumbotics.com