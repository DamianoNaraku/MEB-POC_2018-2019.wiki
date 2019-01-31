This software accept a single command line argument containing a string-encoded JSON with all parameters.
This software can run in 2 different mode: Master and Slave (replica).
The master instances of this program are one doing all the required operation.
The slave instances are there for resilence and fault-recovery.
Each slave is assigned to exactly one master. 
If his master will stop responding for a customizable amount of time, the old master is assumed to be dead and one of the slaves of that master will be the new master.
An usage example for command line arguments is at end of this file.
If you run the application without any parameters it will run with default parameters.
If you run the application with any invalid parameter it will show you the suggested default parameters and will copy them in the clipboard to aid the generation of custom parameters by modifying that default setup.
Therefore i suggest doing the first run with explicitely wrong parameters to get the suggested setup as a starting point and customize that.

The acceptable parameters are:

> _ They indicate the port on which Tool message and intra-communication messages are sent. _
> _ If there is more than 1 partition of BroadcastReceiver running, they must be different, and every partition must have a  different broadcastPort_Slaves port._
> _ It is suggested to separate them anyways._
        public int broadcastPort_Tool, broadcastPort_Slaves;
>  _ Enable gui for debugging purpouse, it is the main bottleneck for performance and it should be disabled in production._
        public bool enableGUI;
 _List of replicas with their own arguments, check the example at end for syntax of setting Slave argument._
        public List<Slave> replicatorsList;
_> If one BroadcastListener is not enough, the load can be partitioned across multiple "master" running toghether and splitting the load. Each muster must be assigned to a different partition number, otherwise their work will overlap generating duplication or messages unaccepted by any master._
_> Every master have his personal replica-Slave list, all with same partition number of master._
_> Basically every partition must hold exactly 1 master and N slaves._
_> myPartitionNumber must be a integer number from 0 to partitionNumbers_Total-1; by default is is the binary value of Mac address (should be unique if not hacked), stored in a integer. __
        public int myPartitionNumber, partitionNumbers_Total;
> _Specify how much thread should be executed for receiving messages in parallel._
> _The default suggested value is computed basing of the logical cores of the hosting machine. _
        public int toolReceiverThreads, slaveReceiverThreads;
> _The broadcast address of your local network_
        public string broadcastAddress;
>_Those field are for debug, each one of them can be independently null._
>_logFile holds general information about thread, buffer, queue, and workload status._
>_errFile holds information about unexpected but recoverable errors, they have little impact on the service, even in the worst case they will just generate the loss of a message._
>_criticalErrFile holds information about unexpected and unrecoverable errors, such as invalid arguments. A single critical error will cause the whole application to stop._
>_toolMsgFile holds information about messages from tools, logged either on the received event or on the kafka-publising-success event, customizable in a following boolean._
>_slaveMsgFile holds information about intra-communication messages across master and slaves of the same partition._
>_In production, for performance reason, it is suggested to keep only the error logs._
>_Ideally they will be never used anyway, so they should not impact the service and there is no reason to disable them. _
        public string logFile, errFile, criticalErrFile, toolMsgFile, slaveMsgFile;
_>if greater than 0 allow notifying multiple message publishing confirmation to the slaves with a single intra-message._
_>the value 0 means the feature is disabledd and there will be a publishing confirm for each message (doubling network load)_
>_the value 1 makes little sense but is not forbidden, it is functionally equal to feature disabled, with worst performance._
>_values greater than 1 are the maximum message publishing confirmed with a single intra-message._
>_if the queue rech 0 messages, a batch-confirmation message will be sent regardless to avoid latency in the notification of slaves, just before the publisher will block itself._
        public int slaveNotifyMode_Batch;
>_true if this running instance has been executed after his slave-master peers._
>_it will announce itself to all peers to dinamically add itself into the partition as a slave._
        public bool dinamicallyStarted;
>_ specify when to log tool messages: when received or when published to kafka._
>_ to avoid logging at all disable both toolMsgFile and enableGUI._
        public bool logToolMsgOnReceive;
>_ Specify if the receiving endpoint for tool and intra-communication broadcast should be exclusively accessed._
>_ That also mean that only one thread for receiver kind can run.
>_ It is suggested to use it only if other applications on this machine are reading that broadcast port, but the better choice would be to simply change the port number argument in both tools and this application if possible._
        public bool exclusiveBind;

 >_List of kafka hosting nodes. Comma-separated with format "http://Address:Port" or "URI:Port"_
        public string KafkaNodes;
 >_The topic in which the tool message should be published._
        public string KafkaTopic;
>_Enables test mode and display performance statistics when the program is closed through GUI, requires enableGUI=true._
        public bool benchmark;

Default arguments suggested for my machine (partly automatically generated):
{"broadcastPort_Tool":20001,"broadcastPort_Slaves":20002,"enableGUI":true,"replicatorsList":[{"ip_string":"192.168.1.100","id":8796095578122,"isSelf":true},{"ip_string":"192.168.1.101","id":8796095578123,"isSelf":false},{"ip_string":"192.168.1.102","id":8796095578124,"isSelf":false}],"myPartitionNumber":0,"partitionNumbers_Total":1,"toolReceiverThreads":2,"slaveReceiverThreads":2,"broadcastAddress":"192.168.1.255","logFile":"C:\\Users\\diama\\Desktop\\Listener_EventLog.txt","errFile":"C:\\Users\\diama\\Desktop\\Listener_Errors.txt","criticalErrFile":"C:\\Users\\diama\\Desktop\\Listener_CriticalErrors.txt","toolMsgFile":"C:\\Users\\diama\\Desktop\\Listener_ToolLog.txt","slaveMsgFile":"C:\\Users\\diama\\Desktop\\Listener_SlaveLog.txt","slaveNotifyMode_Batch":100,"dinamicallyStarted":false,"logToolMsgOnReceive":false,"exclusiveBind":false,"KafkaNodes":"http://localhost:9093, http://localhost:9094, http://localhost:9094","KafkaTopic":"toolsEvents","benchmark":true}