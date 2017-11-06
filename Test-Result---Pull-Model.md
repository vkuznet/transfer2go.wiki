# Transfer2Go Tests - Pull Model

### Resource requirements and Deployment

-  To perform this test we used three machines. 1) Main-agent(CERN VM) 2) Source-server  (CERN VM) 3) Destination-agent (uibo-cms-02.cr.cnaf.infn.it).

-  uibo-cms-02.cr.cnaf.infn.it is one of the grid UIs located at the INFN-CNAF Tier-1 centre of WLCG, in Bologna (Italy). Its RH version is Scientific Linux release 6.9 (Carbon). It has 36GB of RAM and 12 cores (AMD 2.6 GHz).

-  Each of the CERN VMs is M2.small type (2 cores) and has 1.8 GB RAM, 1 VCPU, 10 GB disk space.	

-  This test requires Go 1.8.3 or more recent. Here is the manual to setup the code. [[link](https://github.com/vkuznet/transfer2go/wiki/Installation)]

-  For this test, we used [v01.00.02](https://github.com/vkuznet/transfer2go/releases/tag/v01.00.02) version of the code.

-  There are already predefined config files under the test/config folder. I used HTTP protocol to transfer the data. Also, used sqlite3 database to store the catalogs and requests. 

-  Here is the schema of created db. [[link](https://github.com/vkuznet/transfer2go/blob/master/static/sql/sqlite3/schema.sql)]

- After the setup, build and run the agents on each of these three machines. [Start](https://github.com/vkuznet/transfer2go/blob/master/test/config/main.json#L12) the main agent in pull based model. Register source and destination agent with the main agent.

- For this test, VMs are behind the CERN firewall therefor we used a ssh tunnel between the destination-source and destination-main agent.

![SSHTunnel](https://github.com/vkuznet/transfer2go/blob/master/static/images/test-architecture-2.png)

**Network monitoring tool: iftop (version 1.0pre4)**

- Used to monitor bandwidth, latency and throughput.

- How to read the information: [https://linoxide.com/monitoring-2/iftop-network-traffic/](https://linoxide.com/monitoring-2/iftop-network-traffic/)

---
### Tests

```text
Note: Each and every test is monitored by iftop(monitor network bandwidth) and top(monitor CPU usage/memory) tools. 
The table data provides information about maximum CPU usage and memory usage while transferring the data. The CPU time
represents how much time it requires on source agent and destination agent to complete the transfer process. It is the total 
CPU time the task has used since it started. 
```

###### Test 1/2:  "TRANSFER MONITORING TEST". Check  if file arrives at destination in the same health as the original one (cksum, for example), and monitor a single transfer and its behavior, performance, CPU load on all involved machines.

**Source:**
Ram: 1.8 GB
Type: m2.small
Attached Volume: 15 GB

**Destination**: uibo-cms-03.cr.cnaf.infn.it

<table>
  <tr>
    <td>Source (source-server)</td>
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
    <td>1.1 GB</td>
    <td>0.7</td>
    <td>0.4</td>
    <td>00:00.15</td>
  </tr>
  <tr>
    <td>3.1 GB</td>
    <td>6.0</td>
    <td>0.6</td>
    <td>00:01.1</td>
  </tr>
  <tr>
    <td>5.6 GB</td>
    <td>4.0</td>
    <td>0.5</td>
    <td>00:2.09</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td> Destination ( uibo-cms-03.cr.cnaf.infn.it)</td>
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
    <td>1.1 GB</td>
    <td>93.6</td>
    <td>8.9</td>
    <td>00:09.27</td>
  </tr>
  <tr>
    <td>3.1 GB</td>
    <td>101.2</td>
    <td>20.6</td>
    <td>00:30.88</td>
  </tr>
  <tr>
    <td>5.6 GB</td>
    <td>76.0</td>
    <td>39.7</td>
    <td>00:47.76</td>
  </tr>
</table>


**Screenshots -**[link](https://drive.google.com/drive/folders/0B9xAhdYalMtFSnVWLVhyU1RKQnc?usp=sharing)

**Table Data:**

Case-1 - [gist](https://gist.github.com/rishiloyola/adcc222ce92ca5e1a28a4fa96d3652cd)

Case -2  - [gist](https://gist.github.com/rishiloyola/f994a433affef7b97554edba69ba340d)

Case -3  - [gist](https://gist.github.com/rishiloyola/7e0386ffc8b0f822a18963a9098ed907)  

**Network Rate:**

Peak Rate : 475 Mb

Transferred Data : 1.1 GB

Tool: iftop

[Screen shot](https://drive.google.com/file/d/0B9xAhdYalMtFMllROHNFN3M5LTA/view?usp=sharing)

**Observation:**

- Successfully transferred the files between source-server(VM) and [uibo-cms-03](http://uibo-cms-02) site with the completely verification using adler32 hash.

- Did the measurement of CPU and memory usage using top command. 

- The data during the transfer process is passed through the ssh tunnel. There are basically two ssh tunnels one is between source-server and [uibo-cms-03.cr.cnaf.infn.it](http://uibo-cms-02.cr.cnaf.infn.it)(IP: 131.154.141.247), another one between source-server and [uibo-cms-02.cr.cnaf.infn.it](http://uibo-cms-02.cr.cnaf.infn.it)(main-agent).

- In the table CPU (%) and MEM % are representing maximum threshold.

- In this model destination-agent is using more memory as compared to the push model’s destination agent.

- The total CPU time is almost same in push and pull model.

**Test3:** "DATASET TEST". The next step would be to mimic a dataset (multi-file) transfer, i.e. take a bunch of random files (e.g. 10), could even be replicas of the same one but with different names, trigger a transfer of the entire set (still, on the same A->B path as in point 1), and have them all moved to destination. Monitor how the system behaves, if as expected or not (e.g. sequential? in parallel? how in parallel? who arrives first? all cksum-ok? how long did it took? any configuration change to be tried out?). 

**Source:**

Ram: 1.8 GB

Type: m2.small

Attached Volume: 15 GB

**Destination**: uibo-cms-02.cr.cnaf.infn.it

<table>
  <tr>
    <td>Source (source-server)</td>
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
    <td>3.6</td>
    <td>0.6</td>
    <td>00:02.76</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td> Destination ( uibo-cms-02.cr.cnaf.infn.it)</td>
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
    <td>345.6</td>
    <td>63.5</td>
    <td>2:22.07</td>
  </tr>
</table>


Note: Here cpu usage is greater than 100 that means it is using more than one cpu for this process.

[screen-shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFWmU1RWxPaUNxUHM?usp=sharing)

**Table Data:** [gist](https://gist.github.com/rishiloyola/1d5a3c4775949b5eac51c81dd88cbd2d)

**Network Rate:**

Peak Rate : 585 Mb

Transferred Data : 10 GB

Tool: iftop

**Observation:** 

- In this case, the use of bandwidth completely depends on the how golang is scheduling their go routines. 

- Nature was quite random. Sometimes there was a sudden jump in transfer rate while on the other hand rate limit reached to at its bottom limit.

- There was sudden drop while transferring files because files were not staged. So the agent was on hold for a min.

- Pull model transfers all the files in parallel only. RequestHandler first retrieve all the files and creates separate transfer requests for each file. Then it pass it pass all the requests to the mentioned destination. Push model has logic to transfer files one by one (Logic  - [link](https://github.com/vkuznet/transfer2go/blob/master/core/request.go#L432-L485)).

**Test4:** "INCOMPLETE DATASET TEST". Another step would be to redo test 3 by renaming e.g. 1 file on site A, so it cannot be found. The system is able to tell you that 9 files are transferred and the 10th is impossible?

**Source:**

Ram: 1.8 GB

Type: m2.small

Attached Volume: 15 GB

**Destination**: uibo-cms-03.cr.cnaf.infn.it

<table>
  <tr>
    <td>Source (source-server)</td>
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
    <td>1.1 GB</td>
    <td>48.5</td>
    <td>0.6</td>
    <td>00:04.09</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td> Destination (uibo-cms-03.cr.cnaf.infn.it)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>File Size (9 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>1.1 GB</td>
    <td>668.1</td>
    <td>58.5</td>
    <td>07:39.16</td>
  </tr>
</table>


Note: Here cpu usage is greater than 100 that means it is using more than one cpu for this process.

**Network Rate:**

Peak Rate : 613Mb

Transferred Data : 9.8 GB

Tool: iftop

Top command result: [gist](https://gist.github.com/rishiloyola/273c00731e34c2132d96d04fdced2489)

[Screen shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFVFc0QVVjRS03dGM?usp=sharing)

**Observations**:

- I changed the name of one file and then tried to transfer the 10 files(each 1.1 Gb in size) of the same data set. 

- I am able to transfer all the 9 files successfully.

- For the remaining one file the destination agent keeps trying to pull that file infinite time. I think so we need to stop this infinite pulling chain.

- Although we didn’t successfully pass one file, the destination agent changed the request status on the main agent to "finished". 

- Screen shot of "finished" transfer request. 

![image alt text](image_0.png)

**Test 5:** "MULTI-SOURCE TEST". Another step - if the system allows this - would be to have e.g. 7 files on site A and 3 files on site B, and try to do the same test as point 3 (i.e. complete dataset) and move all 10 files to site C. Is the system able to understand, if 10 files are needed in C, where they are and where to pick them from? (perhaps not yet in the code?)

**Two Sources:**

1. source-server.cern.ch

Ram: 1.8 GB

Type: m2.small

Attached Volume: 15 GB

VCPUs: 1 VCPU

2. Source2.cern.ch

	Ram: 3.7GB

	Type: m2.medium

	VCPUs: 2 VCPU

**Destination**: uibo-cms-03.cr.cnaf.infn.it

	VCPUs: 12 VCPU

	Ram: 35 GB

<table>
  <tr>
    <td>Source-1 (source-server.cern.ch)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Total data(7 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun*)</td>
  </tr>
  <tr>
    <td>7.7 GB</td>
    <td>2.0</td>
    <td>0.6</td>
    <td>00:02.39</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td> Source-2 (source-2.cern.ch)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Total data(3 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>3.3 GB</td>
    <td>1.7</td>
    <td>0.4</td>
    <td>0:01.70</td>
  </tr>
</table>


<table>
  <tr>
    <td> Destination (uibo-cms-03.cr.cnaf.infn.it)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>Total data(3 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>11 GB</td>
    <td>806</td>
    <td>74.3</td>
    <td>7:04.66</td>
  </tr>
</table>


Note: Here cpu usage is greater than 100 that means it is using more than one cpu for this process.

**Table Data:** [gist](https://gist.github.com/rishiloyola/f386106067dc0cdfd8bf039b03430944)

[Screen shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFMFROc282Zk1nTHM?usp=sharing)

**Network Rate:**

Source-1 : source-server.cern.ch

Peak Rate : 628 Mb

Transferred Data : 7.7 GB

Tool: iftop

Source-2 : source-2.cern.ch

Peak Rate : 278 Mb

Transferred Data : 3.3 GB

Tool: iftop

**Observation:**

- I have successfully transferred files from two sources to the one destination. In this case I had one source-2.cern.ch(contains 3 files) site and source-server.cern.ch(contains 7 files) as sources.

- It is taking less amount of time when files are already staged.

**Test 6:** "Site FAILURE TEST". Same as 5, i.e. A+B transferring to C, but switch A OFF (or rename all files there). How does the system behaves?

**Observation:**

- If the host B is down then main agent throws some error and only transfers files which are situated on host A.

[Screen shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFSWtENTVSRGdWalk?usp=sharing)

**Redo: Test4**

**Test4:** "INCOMPLETE DATASET TEST". Another step would be to redo test 3 by renaming e.g. 1 file on site A, so it cannot be found. The system is able to tell you that 9 files are transferred and the 10th is impossible?

**Source:**

Ram: 1.8 GB

Type: m2.small

Attached Volume: 15 GB

**Destination**: uibo-cms-03.cr.cnaf.infn.it

**Code Version:** [v01.00.05](https://github.com/vkuznet/transfer2go/tree/v01.00.05)

<table>
  <tr>
    <td>Source (source-server)</td>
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
    <td>1.1 GB</td>
    <td>2.0</td>
    <td>0.6</td>
    <td>6:08.56</td>
  </tr>
</table>


*Hun=Hundredth

<table>
  <tr>
    <td> Destination (uibo-cms-03.cr.cnaf.infn.it)</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>File Size (9 files)</td>
    <td>CPU Usage (%)</td>
    <td>Memory Usage (%)</td>
    <td>CPU Time (Min:Sec.Hun)</td>
  </tr>
  <tr>
    <td>1.1 GB</td>
    <td>594.3</td>
    <td>59</td>
    <td>0:04.70</td>
  </tr>
</table>


Note: Here cpu usage is greater than 100 that means it is using more than one cpu for this process.

**Network Rate:**

Peak Rate : 594 Mb

Transferred Data : 9.11 GB

Tool: iftop

**Logs:**

Destination: [gist](https://gist.github.com/rishiloyola/29be0af23869c2558aeb665e57860ac4)

Main-agent: [gist](https://gist.github.com/rishiloyola/d75aea0582c38e6a8707f2eb8a49765e)

Source: [gist](https://gist.github.com/rishiloyola/90d65b38e6e09cbd634e24e8f41f07e9)

**Top command:**

Destination: [gist](https://gist.github.com/rishiloyola/ea46ce6e91edfbd214b05398e8fdb788#file-gistfile1-txt-L1)

Source: [gist](https://gist.github.com/rishiloyola/ea46ce6e91edfbd214b05398e8fdb788#file-gistfile1-txt-L306)

[Screen shots](https://drive.google.com/drive/folders/0B9xAhdYalMtFaTFjdVZsM2NNQUU?usp=sharing)

**Observations**:

- I changed the name of one file(file name: file5.root) and then tried to transfer the 10 files(each 1 Gb in size) of the same data set. 

- First it put it on hold for 60 seconds, then 120 seconds, 240 seconds and finally 480 seconds.

- After 480 seconds destination agent discarded the request.

**Throughput Calculation**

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

**Note**: Below mentioned throughput is measured in parallel mode. The overall throughput is greater than the throughput of a single file. In the pull model data is bypassing through the ssh tunnel. There is one ssh tunnel require while pulling the data from source agent. Here is the link to diagram - [link](https://docs.google.com/drawings/d/1S5rNtv9Ypsj-a_USGJgcQ3x_VaWDGIfipmHB2g2YC5s/edit?usp=sharing). While in push model source agent is directly pushing the data to destination agent i.e. without using the ssh tunnel.

**Parallel Transfer**

**Pull Model (Parallel Transfer)**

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
    <td>1509194701</td>
    <td>1509195234</td>
    <td>533</td>
    <td>1.93</td>
    <td>15.44</td>
  </tr>
  <tr>
    <td>file2.root</td>
    <td>1509194701</td>
    <td>1509195137</td>
    <td>436</td>
    <td>2.36</td>
    <td>18.88</td>
  </tr>
  <tr>
    <td>file3.root</td>
    <td>1509194701</td>
    <td>1509194866</td>
    <td>165</td>
    <td>6.24</td>
    <td>49.92</td>
  </tr>
  <tr>
    <td>file4.root</td>
    <td>1509194701</td>
    <td>1509194862</td>
    <td>161</td>
    <td>6.4</td>
    <td>51.2</td>
  </tr>
  <tr>
    <td>file5.root</td>
    <td>1509194701</td>
    <td>1509194868</td>
    <td>167</td>
    <td>6.17</td>
    <td>49.36</td>
  </tr>
  <tr>
    <td>file6.root</td>
    <td>1509194701</td>
    <td>1509195130</td>
    <td>429</td>
    <td>2.4</td>
    <td>19.2</td>
  </tr>
  <tr>
    <td>file7.root</td>
    <td>1509194701</td>
    <td>1509194859</td>
    <td>158</td>
    <td>6.52</td>
    <td>52.16</td>
  </tr>
  <tr>
    <td>file8.root</td>
    <td>1509194701</td>
    <td>1509195281</td>
    <td>580</td>
    <td>1.77</td>
    <td>14.16</td>
  </tr>
  <tr>
    <td>file9.root</td>
    <td>1509194701</td>
    <td>1509195233</td>
    <td>532</td>
    <td>1.93</td>
    <td>15.44</td>
  </tr>
  <tr>
    <td>file10.root</td>
    <td>1509194701</td>
    <td>1509195131</td>
    <td>430</td>
    <td>2.4</td>
    <td>19.2</td>
  </tr>
  <tr>
    <td>Sum of Throughput(Mb/s): 305.02     </td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>


**Push Model (Parallel Transfer)**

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


**Sequential Transfer**

**Note:** I am transferring one by one files of different sizes. In this case the throughput of that transfers process can be equivalent to the overall system’s throughput.

**Pull Model**

<table>
  <tr>
    <td>File Size</td>
    <td>StartTime
(sec)</td>
    <td>EndTime
(sec)</td>
    <td>TotalTime
(sec)</td>
    <td>Throughput
(MB/s)</td>
    <td>Throughput
(Mb/s)</td>
  </tr>
  <tr>
    <td>1 GB</td>
    <td>1509271649</td>
    <td>1509271683</td>
    <td>34</td>
    <td>30.3</td>
    <td>242.4</td>
  </tr>
  <tr>
    <td>3 GB</td>
    <td>1509270070</td>
    <td>1509270437</td>
    <td>367</td>
    <td>8.4</td>
    <td>67.2</td>
  </tr>
</table>


**Push Model**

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


