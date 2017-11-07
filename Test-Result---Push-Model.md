# Transfer2Go Tests - Push Model

#### Test Architecture

![TestArchitecture](https://github.com/vkuznet/transfer2go/blob/master/static/images/test-architecture-1.png)
<!---
Link to diagram: [link](https://docs.google.com/drawings/d/1_TawGpA1CbebWLZIbL3KsLP9RNSXJYqxq8QtI_Om434/edit?usp=sharing)
-->

#### Resource requirements and Deployment

-  To perform this test we used three machines. 1) Main-agent(CERN VM) 2) Source-server  (CERN VM) 3) Destination-agent (uibo-cms-02.cr.cnaf.infn.it). 4) source2 (uibo-cms-03.cr.cnaf.infn.it)

-  uibo-cms-02.cr.cnaf.infn.it and uibo-cms-03.cr.cnaf.infn.it are the grid UIs located at the INFN-CNAF Tier-1 centre of WLCG, in Bologna (Italy). Its RH version is Scientific Linux release 6.9 (Carbon). It has 36GB of RAM and 12 cores (AMD 2.6 GHz).

-  Each of the CERN VMs is M2.small type (2 cores) and has 1.8 GB RAM, 1 VCPU, 10 GB disk space.

-  This test requires Go 1.6 or more recent. Here is the manual to setup the code. [[link](https://github.com/vkuznet/transfer2go/wiki/Installation)]

-  For this test, we used [v00.00.09](https://github.com/vkuznet/transfer2go/releases/tag/v00.00.09) version of the code.

-  There are already predefined config files under the test/config folder. We used HTTP protocol to transfer the data. Also, used sqlite3 database to store the catalogs and requests.

-  Here is the schema of created db. [[link](https://github.com/vkuznet/transfer2go/blob/master/static/sql/sqlite3/schema.sql)]

- After the setup, build and run the agents on each of these three machines. [Start](https://github.com/vkuznet/transfer2go/blob/master/test/config/main.json#L12) the main agent in pull based model. Register source and destination agent with the main agent.

- For this test, VMs are behind the CERN firewall so we need to make a ssh tunnel between the destination-source and destination-main agent.

#### Network monitoring tool: iftop (version 1.0pre4)

- Used to monitor bandwidth, latency and throughput.

- How to read the information of iftop tool: [https://linoxide.com/monitoring-2/iftop-network-traffic/](https://linoxide.com/monitoring-2/iftop-network-traffic/)

#### Setup
To perform the tests we need 4 nodes, the main agent (coordinator), the source agent (which keeps our data) and destination agent (where we'll relocate the data). We define them as following:

```
mainhost=main-agent.cern.ch (Ram: 1.8 GB, Type: m2.small, Attached Volume: 15 GB, VCPUs: 1)
sourcehost1=source-server.cern.ch (Ram: 1.8 GB, Type: m2.small, Attached Volume: 15 GB, VCPUs: 1)
sourcehost2=source-2.cern.ch (Ram: 3.7 GB, Type: m2.medium, VCPUs: 2)
sourcehost3=uibo-cms-03.cr.cnaf.infn.it (VCPUs: 12, Ram: 35 GB)
desthost=uibo-cms-02.cr.cnaf.infn.it (VCPUs: 12, Ram: 35 GB)
```

Visit this [page](https://github.com/vkuznet/transfer2go/wiki/Test-setup) for the detailed setup guide.

***

### Tests

```
Note: Each and every test is monitored by iftop (monitor network bandwidth)
and top(monitors CPU usage/memory) tools. The table data provides information
about maximum CPU usage and memory usage while transferring the data.
The CPU time represents how much time it requires on source agent and 
destination agent to complete the transfer process.
It is the total CPU time the task has used since it started.
```

<br>

#### Test 1/2:  "TRANSFER MONITORING TEST".
_Check  if file arrives at destination in the same health as the original one (cksum, for example), and monitor a single transfer and its behavior, performance, CPU load on all involved machines._

<table>
  <tr>
    <td>sourcehost1</td>
    <td></td>
    <td></td>
    <td></td>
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
    <td> desthost </td>
    <td></td>
    <td></td>
    <td></td>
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


```
Note: Here memory usage is not zero but we have large amount of RAM
and our Go program uses significant amount of memory.
```

**Table Data:** [case0](https://gist.github.com/rishiloyola/80b991ec83defcfad01c15d20407ebd7), [case1](https://gist.github.com/rishiloyola/6cbc7a6a13e69b9a1e547749aa386cc6), [case2](https://gist.github.com/rishiloyola/876963f4f56a9ce340959082eb1e340b), [case3](https://gist.github.com/rishiloyola/486d8618960c80773f89b86c01a3c73a)

**Network Rate:**
Peak Rate : 886 Mb,
Transferred Data : 1 GB,
Tool: iftop

**Observation:**

- Successfully transferred the files between sourcehost1(VM) and desthost site with the completely verification using adler32 hash.

- Did the measurement of CPU and memory usage using top command.

- The data during the transfer process is passed through the ssh tunnel. There are basically two ssh tunnels one is between mainhost and desthost, another one between sourcehost1 and desthost.

- In the table CPU (%) and MEM % are representing maximum threshold.

- According to the above data, we have constant memory usage that means our file copying logic(io.copy) is using constant size of buffer to copy the files. We can increase buffer size in order to reduce the CPU time.

- The CPU time for the destination is usually high because we are calculating hash again to verify the received data.

- It is taking around 2-3 mins(CPU time) to transfer the 15GB file. We can even transfer further than that.

<br>

#### Test3: "DATASET TEST". 
_The next step would be to mimic a dataset (multi-file) transfer, i.e. take a bunch of random files (e.g. 10), could even be replicas of the same one but with different names, trigger a transfer of the entire set (still, on the same A->B path as in point 1), and have them all moved to destination. Monitor how the system behaves, if as expected or not (e.g. sequential? in parallel? how in parallel? who arrives first? all cksum-ok? how long did it took? any configuration change to be tried out?)_

**Case 1**: (Sequential) Transferring 10 files sequentially. This can be the case when these 10 files belongs to same dataset or same blocks. We will transfer all the 10 files together in one common request of particular dataset.

<table>
  <tr>
    <td>sourcehost1</td>
    <td></td>
    <td></td>
    <td></td>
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
    <td> desthost </td>
    <td></td>
    <td></td>
    <td></td>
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


```
Note: Here memory usage is not zero but we have large amount of RAM
and our Go program uses significant amount of memory.
```

**Table Data:** [link](https://gist.github.com/rishiloyola/13de389fc53eaceacbed04aa1f54e8c2)

**Network Rate:**
Peak Rate : 812 Mb,
Transferred Data : 10 GB,
Tool: iftop

**Observation:**
- Successfully transferred 10 files, between sourcehost1 and desthost,  where each belongs to the same data set and block.     
- This process was transferring the files sequentially because we registered only one transfer request for one data set. We can also transfer the same files by registering 10 different transfer requests for each of them(case 2).
- In this approach we are not completely utilizing our bandwidth because we are transferring 10 files one by one.
- Let’s assume our maximum transfer rate can be 850 Mb. So while transferring files chunk wise sometimes one single HTTP request divides data in more than two chunks. This way it can use maximum 350 Mb(1 GB / 3 chunks). Take a look at this screen shots([link](https://drive.google.com/drive/folders/0B9xAhdYalMtFd29DeUd1MXZXUzQ?usp=sharing)). Which will help you to understand why it is not using entire bandwidth for each HTTP request.
- The behavior of this transfer process was quite symmetric. First rise in transfer rate then sudden fall in rate and again jump in a rate.

<br>

#### Case 2: (Parallel) Transfer the same 10 files in parallely. This can be the case when we will register separate transfer requests for each of the files and then transfer all of them parallely.

<table>
  <tr>
    <td>sourcehost1</td>
    <td></td>
    <td></td>
    <td></td>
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
    <td> desthost </td>
    <td></td>
    <td></td>
    <td></td>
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

```
Note: Here memory usage is not zero but we have large amount of RAM
and our Go program uses significant amount of memory.
```

**Table Data:** [link](https://gist.github.com/rishiloyola/d1adb8e78aceb8f453bffb10ec626469)

**Network Rate:**
Peak Rate : 820 Mb,
Transferred Data : 10 GB,
Tool: iftop

**Observation:**
- In this case, the use of bandwidth completely depends on the how golang is scheduling their go routines.
- Nature was quite random. Sometimes there was a sudden jump in transfer rate while on the other hand rate limit reached to at its bottom limit.

<br>

#### Test4: "INCOMPLETE DATASET TEST".
_Another step would be to redo test 3 by renaming e.g. 1 file on site A, so it cannot be found. The system is able to tell you that 9 files are transferred and the 10th is impossible?_

<table>
  <tr>
    <td>sourcehost1</td>
    <td></td>
    <td></td>
    <td></td>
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
    <td> desthost </td>
    <td></td>
    <td></td>
    <td></td>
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

```
Note: Here memory usage is not zero but we have large amount of RAM
and our Go program uses significant amount of memory.
```

**Table Data:** [link](https://gist.github.com/rishiloyola/5401e48f8952018faa743304f38e2be2)

**Network Rate:**
Transferred Data : 8.1 GB,
Tool: iftop

**Observation:**
- Changed the name of two files and then tried to transfer the 10 files of the same dataset.
- Our agent is successfully transferring all the eight files and showing errors for the remaining two files.
- Checkout the errors thrown by source agent over here. [Link](https://drive.google.com/file/d/0B9xAhdYalMtFR2I3a0VuTHdCUTg/view?usp=sharing)
- Need to add some method or field to notify client about these untransferred files. Our agent showing that transfer request is finished instead of showing error for some files.

<br>

#### Test 5: "MULTI-SOURCE TEST".
_Another step - if the system allows this - would be to have e.g. 7 files on site A and 3 files on site B, and try to do the same test as point 3 (i.e. complete dataset) and move all 10 files to site C. Is the system able to understand, if 10 files are needed in C, where they are and where to pick them from? (perhaps not yet in the code?)_

<table>
  <tr>
    <td>sourcehost1</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>File Size (7 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun*)</td>
  </tr>
  <tr>
    <td>7.7 GB</td>
    <td>9.3</td>
    <td>0.7</td>
    <td>7:40.00</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td> sourcehost2 </td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>File Size (3 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>3.3 GB</td>
    <td>21.6</td>
    <td>0.0</td>
    <td>5:00.00 (approx)</td>
  </tr>
</table>

```
Note: Here memory usage is not zero but we have large amount of RAM
and our Go program uses significant amount of memory.
```

**Table Data:** [link](https://gist.github.com/rishiloyola/ddf44568acc316b445f4888d06aecee2)

**Network Rate:**
Pick Rate : 828 Mb,
Transferred Data : 11 GB,
Tool: iftop

**Observation:**
- It works based on this scheduling algorithm. [[link](https://github.com/vkuznet/transfer2go/pull/48)]
- First it fetches all the files for the given dataset. Then it takes union of these files and filters out agents which have given dataset(partially or fully).
- Then it Sorts these filtered agents according to the prediction values of ML model. Now, it starts serving the requests from the highest prediction values to lowermost prediction values. Checks if the source agent is up or not if it is up then submit that request to the destination and do the pull transfer.
- Router can successfully transfer files from two sources to the one destination. In this case there are two sources 1) uibo-cms-03.cr.cnaf.infn.it(contains 3 files) site and one VMs(contains 7 files).

<br>

#### Test 6: "Site FAILURE TEST".
_Same as 5, i.e. A+B transferring to C, but switch A OFF (or rename all files there). How does the system behaves?_

**Observation:**
- It will only transfer the files which are available. Hence, in this case it will only transfer 3 files situated on agent B.

<br>

#### Test7: Transfer throughput of single node. 
_Test how much simultaneous transfers single node can sustain and how it's throughput drops with adding new transfer. Create N files of equal size and start transfers each of them one at a time, i.e. start one, then another, then another. Each time measure how throughput drop if new transfer is added to the pool._

**Conclusion:**

- One thing we can conclude is if the two requests have shared resources then their transfer rates eventually drops and become extremely low(around 20Mb). In the beginning, when transferring two same files(shared resource) the rate was around 20 Mb. While processing those two requests, when we approved one different kind of request to transfer the data. Suddenly, the transfer rate increased and reached up to the 450 Mb.
- With the new transfer request its throughput is sometimes increasing and sometimes decreasing.
- Without having the shared resources, it is sending the data with the avg rate of 400-500Mb.

**Source:** source-server.cern.ch (VM)
Ram: 1.8 GB
Type: m2.small
Attached Volume: 15 GB

**Destination**: uibo-cms-03.cr.cnaf.infn.it

**File size :** 1 GB

**Sequential Transfer**: One by one adding requests.

<table>
  <tr>
    <td>File Number</td>
    <td>CPU Usage (%)</td>
    <td>RAM Usage (%)</td>
    <td>Throughput</td>
  </tr>
  <tr>
    <td>Initially</td>
    <td>0.7</td>
    <td>0.7</td>
    <td>0</td>
  </tr>
  <tr>
    <td>1. </td>
    <td>7.3</td>
    <td>0.7</td>
    <td>0</td>
  </tr>
  <tr>
    <td>2. </td>
    <td>9.3</td>
    <td>0.7</td>
    <td>300 Mb</td>
  </tr>
  <tr>
    <td>3.</td>
    <td>7.0</td>
    <td>0.7</td>
    <td>535 Mb</td>
  </tr>
  <tr>
    <td>4.</td>
    <td>8.6</td>
    <td>0.7</td>
    <td>620 Mb</td>
  </tr>
  <tr>
    <td>5.</td>
    <td>7.6</td>
    <td>0.7</td>
    <td>551 Mb</td>
  </tr>
  <tr>
    <td>6. </td>
    <td>6.0</td>
    <td>0.7</td>
    <td>624 Mb</td>
  </tr>
  <tr>
    <td>7.</td>
    <td>7.3</td>
    <td>0.8</td>
    <td>605 Mb</td>
  </tr>
  <tr>
    <td>8.</td>
    <td>7.6</td>
    <td>0.8</td>
    <td>610 Mb</td>
  </tr>
  <tr>
    <td>9.</td>
    <td>7.3</td>
    <td>0.8</td>
    <td>627 Mb</td>
  </tr>
  <tr>
    <td>10.</td>
    <td>6.6</td>
    <td>0.8</td>
    <td>676 Mb</td>
  </tr>
  <tr>
    <td>End</td>
    <td>0.3</td>
    <td>0.7</td>
    <td>Decreased to 0</td>
  </tr>
</table>


**Parallel Transfer**: Together submitting 1, 2, … 10 transfer requests. Here peak throughput refers to a throughput of a node, i.e. all files in transfer combined.

<table>
  <tr>
    <td>Total Files (N)</td>
    <td>Max CPU Usage (%)</td>
    <td>Max RAM Usage (%)</td>
    <td>Peak Throughput</td>
    <td>Errors</td>
  </tr>
  <tr>
    <td>1</td>
    <td>6.3</td>
    <td>0.5</td>
    <td>750 Mb</td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>4.3</td>
    <td>0.6</td>
    <td>485 Mb</td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td>7.6</td>
    <td>0.7</td>
    <td>701 Mb</td>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td>8.0</td>
    <td>0.7</td>
    <td>661 Mb</td>
    <td></td>
  </tr>
  <tr>
    <td>7</td>
    <td>11.0</td>
    <td>0.7</td>
    <td>911 Mb</td>
    <td>On main-agent: database is locked</td>
  </tr>
  <tr>
    <td>10</td>
    <td>10.6</td>
    <td>0.8</td>
    <td>907 Mb</td>
    <td>On main-agent: database is locked</td>
  </tr>
</table>


---

### Throughput Calculation

**Source:**  
Host: source-server.cern.ch  
Ram: 1.8 GB  
CPU: 1  
Type: m2.small  
Attached Volume: 15 GB  

**Destination**:  
Host: uibo-cms-03.cr.cnaf.infn.it  
Ram: 36GB  
Core: 12 cores  

**Data:**
10 files of same dataset. Size of each file is 1GB.

**Code Version:** [v01.00.05](https://github.com/vkuznet/transfer2go/tree/v01.00.05)

#### Parallel Transfer

```
Note: Below mentioned throughput is measured in parallel mode.
The overall throughput is greater than the throughput of a 
single file. In the pull model data is bypassing through the
ssh tunnel. There is one ssh tunnel require while pulling the
data from source agent. While in push model source agent is 
directly pushing the data to destination agent i.e. without
using the ssh tunnel.
```

<table>
  <tr>
    <td>File Name</td>
    <td>Start Time
(sec)</td>
    <td>End Time
(sec)</td>
    <td>Total Time
(sec)</td>
    <td>Throughput
(MB/s)</td>
    <td>Throughput
(Mb/s)</td>
  </tr>
  <tr>
    <td>file1.root</td>
    <td>1509217078</td>
    <td>1509217842</td>
    <td>764</td>
    <td>1.28</td>
    <td>10.24</td>
  </tr>
  <tr>
    <td>file2.root</td>
    <td>1509217078</td>
    <td>1509217891</td>
    <td>813</td>
    <td>1.26</td>
    <td>10.08</td>
  </tr>
  <tr>
    <td>file3.root</td>
    <td>1509217078</td>
    <td>1509217645</td>
    <td>567</td>
    <td>1.81</td>
    <td>14.48</td>
  </tr>
  <tr>
    <td>file4.root</td>
    <td>1509217078</td>
    <td>1509217609</td>
    <td>531</td>
    <td>1.93</td>
    <td>15.44</td>
  </tr>
  <tr>
    <td>file5.root</td>
    <td>1509217078</td>
    <td>1509217785</td>
    <td>707</td>
    <td>1.45</td>
    <td>11.6</td>
  </tr>
  <tr>
    <td>file6.root</td>
    <td>1509217078</td>
    <td>1509217766</td>
    <td>688</td>
    <td>1.49</td>
    <td>11.92</td>
  </tr>
  <tr>
    <td>file7.root</td>
    <td>1509217078</td>
    <td>1509217722</td>
    <td>644</td>
    <td>1.59</td>
    <td>12.72</td>
  </tr>
  <tr>
    <td>file8.root</td>
    <td>1509217078</td>
    <td>1509217878</td>
    <td>800</td>
    <td>1.26</td>
    <td>10.08</td>
  </tr>
  <tr>
    <td>file9.root</td>
    <td>1509217078</td>
    <td>1509217785</td>
    <td>707</td>
    <td>1.34</td>
    <td>10.72</td>
  </tr>
  <tr>
    <td>file10.root</td>
    <td>1509217078</td>
    <td>1509217757</td>
    <td>679</td>
    <td>1.51</td>
    <td>12.08</td>
  </tr>
  <tr>
    <td>Sum of Throughput(Mb/s): 119.36     </td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>


#### Sequential Transfer

```
Note: We transferred files of different sizes one by one.
In this case the throughput of that transfers process can be
equivalent to the overall system’s throughput.
```

<table>
  <tr>
    <td>File Size</td>
    <td>StartTime
(sec)</td>
    <td>EndTime
(sec)</td>
    <td>Total Time
(sec)</td>
    <td>Throughput
(MB/s)</td>
    <td>Throughput
(Mb/s)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>1509271362</td>
    <td>1509271477</td>
    <td>115</td>
    <td>8.95</td>
    <td>71.6</td>
  </tr>
  <tr>
    <td>3 GB</td>
    <td>1509270793</td>
    <td>1509271150</td>
    <td>357</td>
    <td>8.64</td>
    <td>69.12</td>
  </tr>
</table>
