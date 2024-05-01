## Introduction

While going through constructed Defense course we were learning about ETW (Event tracing for windows) and how it could be used as a logging source.
By default this is not on. Do not know the reason it is not on. ETW is a way to log telemetry on the kernel-level. 
For example if we were to use a C2 to load a binary into .net assembly to run against a victim machine this would not show in windows event viewer.
As this type of telemetry is not logged by windows event viewer by default. 

It is possible to turn on logging through an azure vm (https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-sources-event-tracing-windows)
                                                                           
One could view this type telemetry by using commercial EDR products or using a tool called SkilkETW. To view the events we would need
to see the Microsoft-Windows-DotNETRuntime. 

## Example
We can see this by running "logman query providers | findstr "Microsoft-Windows-DotNETRuntime". We will explain the logman later on.
If we ran this command we will see the provider as well as it's GUID.

`Microsoft-Windows-DotNETRuntime          {E13C0D23-CCBC-4E12-931B-D9CC2EEE27E4}`

`Microsoft-Windows-DotNETRuntimeRundown   {A669021C-C450-4609-A035-5AF59AF4DF18}`

For more details about this runtime we can run "logman query providers "Microsoft-Windows-DotNETRuntime" in cmd

![image](https://github.com/protege987/ETW/assets/16273220/103d93fe-5c1e-42df-9d2c-8f939ba214ea)

## How does ETW work?
Let us step back. How does ETW work?
From microsoft learn (https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing)

The Event Tracing API is broken into three distinct components:

    Controllers, which start and stop an event tracing session and enable providers
    Providers, which provide the events
    Consumers, which consume the events

![diagram shows the event tracing model](https://learn.microsoft.com/en-us/windows/win32/etw/images/etdiag2.png)

Source : https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing

From the command ran earlier (logman) this is a controller. It is able to stop and start as well as create a event trace session.
You can view more about it by running logman /? as seen below.

![image](https://github.com/protege987/ETW/assets/16273220/c4d2a238-575e-47d6-a9ef-febb273a62d4)

Now we know about 1 controller as they are more but I've only read about this one (logman) we'll get to the rest another day maybe.
We can see logman is able stop, start, create and delete an event trace.
With logman we are able to see the providers as well which there are many windows built-in providers but also
many third party providers as well.

Considering there are so many providers they would be generating a lot of events if they were being logged.
Note: if using using logman use | findstr "cat" to help your eyes
Going back to the following command : 

`Provider                                 GUID`

`Microsoft-Windows-DotNETRuntime          {E13C0D23-CCBC-4E12-931B-D9CC2EEE27E4}`

`Value               Keyword              Description`

`0x0000000000000001  GCKeyword            GC`

`0x0000000000000002  GCHandleKeyword      GCHandle`

`0x0000000000000004  FusionKeyword        Binder`

`0x0000000000000008  LoaderKeyword        Loader`

`0x0000000000000010  JitKeyword           Jit`

We can see a keyword. What is a keyword?
The keyword tell us about the processes (events) the provider generates while it is running. 
There are tools such as ETWexplorer (https://github.com/zodiacon/EtwExplorer) which can provide more detailed information. 
ETW is also viewable in windows resource monitor. 

![image](https://github.com/protege987/ETW/assets/16273220/743c9be8-ae48-4808-bea8-1a203d0d1944)

The keywords can be thought of as information about the events the provider is producing. We can see which processes are using the provider and can provide location of a windows log.

For example let us look at a Microsoft related provider. 
Note: if using findstr it will be case-sensitive 

![image](https://github.com/protege987/ETW/assets/16273220/246215a5-d667-48fc-83b3-cacbfd53fa64)

To avoid this use the /i option

![image](https://github.com/protege987/ETW/assets/16273220/0f1dd231-3333-4198-b616-b044ae431c69)

Example:
![image](https://github.com/protege987/ETW/assets/16273220/7818f706-aed9-4585-b67d-2e29e48feb08)

## Let us look at Microsoft-Windows-NetworkProfile Provider

![image](https://github.com/protege987/ETW/assets/16273220/26be66fc-b4f7-4841-ae85-9f88149d2d97)

![image](https://github.com/protege987/ETW/assets/16273220/96d85c32-2678-49d0-a8e8-cdd1ef8d17b4)

From the PID we translate it from hex to decimal using [uint32] ""

![image](https://github.com/protege987/ETW/assets/16273220/6a52270e-84e4-441d-8bf4-db8dcb7153eb)

![image](https://github.com/protege987/ETW/assets/16273220/e495be20-5b68-4e1e-87a0-bcb16396dcbd)

From the PID we can see explorer[.]exe process is using this provider and we can use the PID
to look for the process through tasklist or get-process to learn more about it.

![image](https://github.com/protege987/ETW/assets/16273220/0ce8504b-adc0-4c8b-bd3c-bb512063277b)

We can see from this provider an event log giving information about the network.
This information is about the state of the network changing. 

![image](https://github.com/protege987/ETW/assets/16273220/04056ed2-5b35-481f-a367-3cb6bb81eaea)


Here we can the keywords, the event logs created, processes using this provider. 
Below we can see an event log matching one of the keywords. 

`Event viewer > Windows logs > Applications and Service logs > Microsoft`

![image](https://github.com/protege987/ETW/assets/16273220/647260e7-0e15-4129-8c03-601e5b903311)

This is barely scratching the surface but we can see that ETW is able to provide quite a bit of information about what is 
happening on the endpoint which can help us understand more about attacks, how to detect and prevent them.

### Resources :
* https://www.ired.team/miscellaneous-reversing-forensics/windows-kernel-internals/etw-event-tracing-for-windows-101
* https://bmcder.com/blog/a-begginers-all-inclusive-guide-to-etw
* https://nasbench.medium.com/a-primer-on-event-tracing-for-windows-etw-997725c082bf
* https://learn.microsoft.com/en-us/message-analyzer/system-etw-provider-event-keyword-level-settings
* https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing
* https://github.com/mandiant/SilkETW
* https://github.com/nasbench/EVTX-ETW-Resources
* https://learn.microsoft.com/en-us/azure/azure-monitor/agents/data-sources-event-tracing-windows
* https://www.youtube.com/watch?v=TUR-L9AtzQE
* https://www.youtube.com/watch?v=-i_xAF7JqyA
* https://github.com/zodiacon/EtwExplorer