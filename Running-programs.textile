<p>
<u><b>Important remark for people who are still using Dumbo 0.20</b>:</u> The <i>dumbo</i> command mentioned below is the one installed by the optional installation step described in [[Building and installing]]. If you only installed Dumbo as part of Hadoop, then you:
</p>

* cannot run programs locally on UNIX,
* have to omit the <i>-hadoop</i> option when you execute <i>contrib/dumbo/bin/dumbo</i> to start a distributed run of a program.

h2. Locally on UNIX

<p>
If you completed both the mandatory and optional installation steps described in [[Building and installing]], then you can run a Dumbo program <i>program.py</i> locally as follows:
<pre><code>$ dumbo start program.py -input input.txt -output output.txt
$ dumbo cat output.txt | more
</code></pre>
</p>

Other useful options for local runs are:

* -inputformat &lt;name of inputformat&gt; <i>("text" by default)</i>
* -input &lt;additional input path&gt;
* -python &lt;python command to use&gt; <i>("python" by default)</i>
* -libegg &lt;path to egg&gt; <i>(this egg gets put in the Python path)</i>
* -cmdenv  &lt;env var name&gt;=&lt;value&gt;
* -pv yes <i>(use "pv" to display progress info)</i>
* -addpath yes <i>(replace each input key by a tuple consisting of the path of the corresponding input file and the original key)</i>
* -fake yes <i>(fake run, only prints the underlying shell commands but does not actually execute them)</i>
* -memlimit &lt;number of bytes&gt; <i>(set an upper limit on the amount of memory that can be used)</i>

h2. Distributed on Hadoop 

<p>
To run a program on Hadoop, you basically just have to add the <i>-hadoop</i> option:
<pre><code>$ dumbo start program.py -hadoop <path to local hadoop> \
-input <DFS input path> -output <DFS output path>
$ dumbo cat <DFS output path> -hadoop <path to local hadoop> | more
</code></pre>
</p>

Other useful options are (see also the  Hadoop streaming "page":http://hadoop.apache.org/core/docs/r0.15.2/streaming.html and "wiki":http://wiki.apache.org/hadoop/HadoopStreaming):

* -inputformat &lt;name of inputformat (class)&gt; <i>("auto" by default)</i>
* -outputformat &lt;name of outputformat (class)&gt; <i>("sequencefile" by default)</i>
* -input &lt;additional DFS input path&gt;
* -python &lt;python command to use on nodes&gt; <i>("python" by default)</i>
* -name &lt;job name&gt; <i>("program.py" by default)</i>
* -nummaptasks &lt;number&gt;
* -numreducetasks &lt;number&gt; <i>(no sorting or reducing will take place if this is 0)</i>
* -priority &lt;priority value&gt; <i>("NORMAL" by default)</i>
* -libjar &lt;path to jar&gt; <i>(this jar gets put in the class path)</i>
* -libegg &lt;path to egg&gt; <i>(this egg gets put in the Python path)</i>
* -file &lt;local file&gt; <i>(this file will be put in the dir where the python program gets executed)</i>
* -cachefile hdfs://&lt;host&gt;:&lt;fs_port&gt;/&lt;path to file&gt;#&lt;link name&gt; <i>(a link "&lt;link name&gt;" to the given file will be in the dir)</i>
* -cachearchive hdfs://&lt;host&gt;:&lt;fs_port&gt;/&lt;path to jar&gt;#&lt;link name&gt; <i>(link points to dir that contains files from given jar)</i>
* -cmdenv  &lt;env var name&gt;=&lt;value&gt;
* -pypath &lt;colon-delimited list of paths&gt; <i>(these paths are appended to the PYTHONPATH environment variable and are included in sys.path)</i>
* -hadoopconf &lt;property name&gt;=&lt;value&gt;
* -addpath yes <i>(replace each input key by a tuple consisting of the path of the corresponding input file and the original key)</i>
* -fake yes <i>(fake run, only prints the underlying shell commands but does not actually execute them)</i>
* -memlimit &lt;number of bytes&gt; <i>(set an upper limit on the amount of memory that can be used)</i>
* -preoutputs yes <i>(don't delete intermediate output results - can be useful for debugging when running multiple map/red iterations)</i>
* -queue &lt;name of queue to run in&gt;