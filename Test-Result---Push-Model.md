## Transfer2Go Tests

### Test Architecture:

![TestArchitecture](https://github.com/vkuznet/transfer2go/blob/master/static/images/test-architecture-1.png)
<!---
Link to diagram: [link](https://docs.google.com/drawings/d/1_TawGpA1CbebWLZIbL3KsLP9RNSXJYqxq8QtI_Om434/edit?usp=sharing)
-->

### Resource requirements and Deployment

-  To perform this test I used three machines. 1) Main-agent(CERN VM) 2) Source-server  (CERN VM) 3) Destination-agent (uibo-cms-02.cr.cnaf.infn.it).

-  uibo-cms-02.cr.cnaf.infn.it is one of the grid UIs located at the INFN-CNAF Tier-1 centre of WLCG, in Bologna (Italy). Its RH version is Scientific Linux release 6.9 (Carbon).

-  Each of the CERN VMs is M2.small type and has 1.8 GB RAM, 1 VCPU, 10 GB disk space.

-  This test requires Go 1.6 or more recent. Here is the manual to setup the code. [[link](https://github.com/vkuznet/transfer2go/wiki/Installation)]

-  For this test, I used [v00.00.09](https://github.com/vkuznet/transfer2go/releases/tag/v00.00.09) version of the code.

-  There are already predefined config files under the test/config folder. I used HTTP protocol to transfer the data. Also, used sqlite3 database to store the catalogs and requests.

-  Here is the schema of created db. [[link](https://github.com/vkuznet/transfer2go/blob/master/static/sql/sqlite3/schema.sql)]

- After the setup, build and run the agents on each of these three machines. [Start](https://github.com/vkuznet/transfer2go/blob/master/test/config/main.json#L12) the main agent in pull based model. Register source and destination agent with the main agent.

- For this test, VMs are behind the CERN firewall so we need to make a ssh tunnel between the destination-source and destination-main agent.

- Original text for this test can be found [here](https://docs.google.com/document/d/1UUXQIuef8_UTwpABDfjiW934P9RrVEWJMcknIKqRZ8A/edit)

### Network monitoring tool: iftop (version 1.0pre4)

- Used to monitor bandwidth, latency and throughput.

- How to read the information: [https://linoxide.com/monitoring-2/iftop-network-traffic/](https://linoxide.com/monitoring-2/iftop-network-traffic/)



## Tests

**Note:** Each and every test is monitored by iftop(monitor network bandwidth) and top(monitor CPU usage/memory) tools. The table data provides information about maximum CPU usage and memory usage while transferring the data. The CPU time represents how much time it requires on source agent and destination agent to complete the transfer process. It is the total CPU time the task has used since it started.

**Test 1/2:**  "TRANSFER MONITORING TEST". Check  if file arrives at destination in the same health as the original one (cksum, for example), and monitor a single transfer and its behavior, performance, CPU load on all involved machines.

**Source:**

Ram: 1.8 GB
Type: m2.small
Attached Volume: 15 GB

**Destination**: uibo-cms-02.cr.cnaf.infn.it
<br>

<table>
  <tr>
    <td colspan="4" align="center" > <b>Source (source-server)</b> </td>
  </tr>
  <tr>
    <td>File Size</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun*)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>10.0</td>
    <td>0.6</td>
    <td>00:00.87</td>
  </tr>
  <tr>
    <td>1.3 GB</td>
    <td>11.3</td>
    <td>0.5</td>
    <td>00:01.23</td>
  </tr>
  <tr>
    <td>5.2 GB</td>
    <td>13.6</td>
    <td>0.5</td>
    <td>00:6.33</td>
  </tr>
  <tr>
    <td>15 GB</td>
    <td>9.0</td>
    <td>0.6</td>
    <td>00:14.42</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td colspan="4" align="center" > <b>Destination ( uibo-cms-02.cr.cnaf.infn.it)</b> </td>
  </tr>
  <tr>
    <td>File Size</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>86.3</td>
    <td>0.0</td>
    <td>00:09.54</td>
  </tr>
  <tr>
    <td>1.3 GB</td>
    <td>91.0</td>
    <td>0.0</td>
    <td>00:13.14</td>
  </tr>
  <tr>
    <td>5.2 GB</td>
    <td>88.0</td>
    <td>0.0</td>
    <td>00:41.75</td>
  </tr>
  <tr>
    <td>15 GB</td>
    <td>70.3</td>
    <td>0.0</td>
    <td>01:58.36</td>
  </tr>
</table>


**Note:** Here memory usage is not zero but we have large amount of RAM and our Go program uses significant amount of memory.

**Table Data:**

Case-0 - [gist](https://gist.github.com/rishiloyola/80b991ec83defcfad01c15d20407ebd7)

Case -1  - [gist](https://gist.github.com/rishiloyola/6cbc7a6a13e69b9a1e547749aa386cc6)

Case -2  - [gist](https://gist.github.com/rishiloyola/876963f4f56a9ce340959082eb1e340b)  

Case -3  - [gist](https://gist.github.com/rishiloyola/486d8618960c80773f89b86c01a3c73a)

<br>

**Network Rate:**

Peak Rate : 886 Mb

Transferred Data : 1 GB

Tool: iftop

[Screen shot](https://drive.google.com/file/d/0B9xAhdYalMtFYXJvd3JMekR3WTA/view?usp=sharing)

<br>

**Observation:**

- Successfully transferred the files between source-server(VM) and [uibo-cms-02](uibo-cms-02) site with the completely verification using adler32 hash.

- Did the measurement of CPU and memory usage using top command.

- The data during the transfer process is passed through the ssh tunnel. There are basically two ssh tunnels one is between main-agent and [uibo-cms-02.cr.cnaf.infn.it](uibo-cms-02.cr.cnaf.infn.it)(IP: 131.154.141.246), another one between source-server and [uibo-cms-02.cr.cnaf.infn.it](uibo-cms-02.cr.cnaf.infn.it).

- In the table CPU (%) and MEM % are representing maximum threshold.

- According to the above data, we have constant memory usage that means our file copying logic(io.copy) is using constant size of buffer to copy the files. We can increase buffer size in order to reduce the CPU time.

- The CPU time for the destination is usually high because we are calculating hash again to verify the received data.

- It is taking around 2-3 mins to transfer the 15GB file. We can even transfer further than that.

**Test3:** "DATASET TEST". The next step would be to mimic a dataset (multi-file) transfer, i.e. take a bunch of random files (e.g. 10), could even be replicas of the same one but with different names, trigger a transfer of the entire set (still, on the same A->B path as in point 1), and have them all moved to destination. Monitor how the system behaves, if as expected or not (e.g. sequential? in parallel? how in parallel? who arrives first? all cksum-ok? how long did it took? any configuration change to be tried out?)

**Case 1**: (Sequential) Transferring 10 files sequentially. This can be the case when these 10 files belongs to same dataset or same blocks. We will transfer all the 10 files together in one common request of particular dataset.

**Source:**

Ram: 1.8 GB

Type: m2.small

Attached Volume: 15 GB

**Destination**: uibo-cms-02.cr.cnaf.infn.it

<br>

<table>
  <tr>
    <td colspan="4" align="center" > <b>Source-server</b> </td>
  </tr>
  <tr>
    <td>File Size (10 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun*)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>8.7</td>
    <td>0.6</td>
    <td>00:11.07</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td colspan="4" align="center" > <b>Destination ( uibo-cms-02.cr.cnaf.infn.it)</b> </td>
  </tr>
  <tr>
    <td>File Size (10 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>69.1</td>
    <td>0.0</td>
    <td>01:35.60</td>
  </tr>
</table>


**Note:** Here memory usage is not zero but we have large amount of RAM and our Go program uses significant amount of memory.

**Table Data:** [gist](https://gist.github.com/rishiloyola/13de389fc53eaceacbed04aa1f54e8c2)

<br>

**Network Rate:**

Pick Rate : 812 Mb

Transferred Data : 10 GB

Tool: iftop

[screen-shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFd29DeUd1MXZXUzQ?usp=sharing)

<br>

**Observation:**

- In this case, I successfully transferred 10 files, between source-server(VM) and uibo-cms-02 site,  where each belongs to the same data set and block.     

- This process was transferring the files sequentially because I registered only one transfer request which for one data set. I can also transfer the same files by registering 10 different transfer requests for each of them(case 2).

- In this approach we are not completely utilizing our bandwidth because we are transferring 10 files by 10 different HTTP requests.

- Let’s assume our maximum transfer rate can be 850 Mb. So while transferring chunk wise sometimes one single HTTP request divides data in more than two chunks. This way it can use maximum 350 Mb(1 GB / 3 chunks). Take a look at this screen shots([link](https://drive.google.com/drive/folders/0B9xAhdYalMtFd29DeUd1MXZXUzQ?usp=sharing)). Which will help you to understand why it is not using entire bandwidth for each HTTP request.

- The behaviour of the transfer was quite symmetric. First rise in transfer rate then sudden fall in rate and again jump in a rate.

**Case 2:** (Parallel) Transfer the same 10 files in parallely. This can be the case when we will register separate transfer requests for each of the files and then transfer all of them parallely.

**Source:**
Ram: 1.8 GB
Type: m2.small
Attached Volume: 15 GB

**Destination**: uibo-cms-02.cr.cnaf.infn.it

<br>

<table>
  <tr>
    <td colspan="4" align="center" > <b>Source-server</b> </td>
  </tr>
  <tr>
    <td>File Size (10 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun*)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>67.0</td>
    <td>0.6</td>
    <td>00:10.1</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td colspan="4" align="center" > <b>Destination ( uibo-cms-02.cr.cnaf.infn.it)</b> </td>
  </tr>
  <tr>
    <td>File Size (10 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>84.6</td>
    <td>0.0</td>
    <td>02:17.06</td>
  </tr>
</table>


**Note:** Here memory usage is not zero but we have large amount of RAM and our Go program uses significant amount of memory.

**Table Data:** [gist](https://gist.github.com/rishiloyola/d1adb8e78aceb8f453bffb10ec626469)

**Network Rate:**
Pick Rate : 820 Mb
Transferred Data : 10 GB
Tool: iftop

[screen-shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFRWc0SU5raVNYaGc?usp=sharing)

<br>

**Observation:**

- In this case, the use of bandwidth completely depends on the how golang is scheduling their go routines.

- Nature was quite random. Sometimes there was a sudden jump in transfer rate while on the other hand rate limit reached to at its bottom limit.

<br>

**Test4:** "INCOMPLETE DATASET TEST". Another step would be to redo test 3 by renaming e.g. 1 file on site A, so it cannot be found. The system is able to tell you that 9 files are transferred and the 10th is impossible?

**Source:**
Ram: 1.8 GB
Type: m2.small
Attached Volume: 15 GB

**Destination**: uibo-cms-02.cr.cnaf.infn.it

<br>

<table>
  <tr>
    <td colspan="4" align="center" > <b>Source-server</b> </td>
  </tr>
  <tr>
    <td>File Size (10 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun*)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>7.0</td>
    <td>0.6</td>
    <td></td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td colspan="4" align="center" > <b>Destination ( uibo-cms-02.cr.cnaf.infn.it)</b> </td>
  </tr>
  <tr>
    <td>File Size (10 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>75.0</td>
    <td>0.0</td>
    <td></td>
  </tr>
</table>


**Note:** Here memory usage is not zero but we have large amount of RAM and our Go program uses significant amount of memory.

**Table Data:** [gist](https://gist.github.com/rishiloyola/5401e48f8952018faa743304f38e2be2)

<br>

**Network Rate:**
Pick Rate :
Transferred Data : 8.1 GB
Tool: iftop

[screen-shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFVWZ1ek0wNjBQS3M?usp=sharing)

<br>

**Observation:**

- I changed the name of two files and then tried to transfer the 10 files of same data set.

- Our agent is successfully transferring all the eight files and showing errors for the remaining two files.

- Checkout the errors it is throwing by source agent over here. [Link](https://drive.google.com/file/d/0B9xAhdYalMtFR2I3a0VuTHdCUTg/view?usp=sharing)

- Need to add some method or field to notify about these untransferred files. Our agent showing that transfer request is finished instead of showing error for some files.

<br>

**Test 5:** "MULTI-SOURCE TEST". Another step - if the system allows this - would be to have e.g. 7 files on site A and 3 files on site B, and try to do the same test as point 3 (i.e. complete dataset) and move all 10 files to site C. Is the system able to understand, if 10 files are needed in C, where they are and where to pick them from? (perhaps not yet in the code?)

NOTE: Need to make changes in code. Perhaps this can be done after implementing smart router. Currently we have to mention about specific source in the requests.

<br>

**Test 6:** "Site FAILURE TEST". Same as 5, i.e. A+B transferring to C, but switch A OFF (or rename all files there). How does the system behaves?

 NOTE: Need to make changes in code. Perhaps this can be done after implementing smart router.

**Test7:** Transfer throughput of single node. Test how much simultaneous transfers single node can sustain and how it's throughput drops with adding new transfer. Create N files of equal size and start transfers each of them one at a time, i.e. start one, then another, then another. Each time measure how throughput drop if new transfer is added to the pool.

**Conclusion:**

- I performed this test. One thing I can conclude is if the two requests have shared resources then their transfer rates eventually drops and become extremely low(around 20Mb). In the beginning, I was transferring two same files(shared resource) with the rate of 20 Mb. While processing those two requests, I approved one different kind of request to transfer the data. Suddenly, the transfer rate increased and reached up to the 450 Mb.

- With the adding a new transfer request its throughput is sometimes increasing and sometimes decreasing. I didn't see any specific changes in its throughput.

- Without having the shared resources, it is sending the data with the rate of 400-500Mb.
