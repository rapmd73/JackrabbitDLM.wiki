# JackrabbitDLM Wiki

## Introduction

JackrabbitDLM is a Distributed Lock Manager (DLM) designed to manage locks and temporary data storage in a networked environment. It operates as a daemon, listening on a specified port for incoming requests in JSON format. These requests can include actions such as locking, unlocking, retrieving, storing, and erasing memory references. The system ensures that lock ownership is maintained by associating each lock with a unique ID, preventing unauthorized access. If a lock expires or is explicitly released, it becomes available for reassignment. The program logs all actions for auditing and debugging purposes. By leveraging a non-blocking socket interface, JackrabbitDLM efficiently handles multiple simultaneous connections, making it suitable for distributed applications requiring concurrency control and temporary state management.

## Security and Access Control

Access control is the responsibility of the user's firewall. JackrabbitDLM does not provide authentication or access restrictions, and Python is NOT a substitution for proper system security. Users must ensure that their firewall and network configurations restrict access to authorized clients only. It is crucial to implement proper security measures to prevent unauthorized access to the service.

## Features

- **Distributed Lock Management:** Ensures resource locking across multiple clients.
- **Temporary Data Storage:** Supports storing and retrieving data with expiration control.
- **Concurrency Control:** Handles multiple simultaneous requests using non-blocking sockets.
- **Security and Ownership Control:** Prevents unauthorized access to locked resources.

## How It Works

1. **Listening for Requests:** The daemon listens on a specified port for incoming JSON-formatted requests.
1. **Processing Payloads:** Each request contains an action (Lock, Unlock, Get, Put, Erase) and relevant parameters such as ID, FileName, and Expiry.
1. **Lock Management:** 
   - New locks are assigned to the requesting ID.
   - Expired locks are reset and reassigned.
   - Unauthorized unlock or modification attempts are denied.
1. **Data Storage:**
   - `Put` stores data with an expiration time.
   - `Get` retrieves stored data if the requesting ID owns it.
   - `Erase` removes stored data upon owner request.
1. **Non-blocking Operation:** The system handles multiple connections simultaneously without blocking, improving efficiency in distributed environments.

## JSON Request Examples
- **Lock a Resource:**
  ```json
  { "ID":"DEADBEEF", "FileName":"testData", "Action":"Lock", "Expire":"300" }
  ```
- **Unlock a Resource:**
  ```json
  { "ID":"DEADBEEF", "FileName":"testData", "Action":"Unlock" }
  ```
- **Store Data:**
  ```json
  { "ID":"DEADBEEF", "FileName":"testData", "Action":"Put", "Expire":"300", "DataStore":"Blah" }
  ```
- **Retrieve Data:**
  ```json
  { "ID":"DEADBEEF", "FileName":"testData", "Action":"Get" }
  ```
- **Erase Data:**
  ```json
  { "ID":"DEADBEEF", "FileName":"testData", "Action":"Erase" }
  ```

## Usage
To start the JackrabbitDLM service, run the script with an optional host and port:
```sh
./JackrabbitDLM [host] [port]
```
By default, it binds to all interfaces (`0.0.0.0`) and listens on port `37373`.

## Supporting Library

The **Locker** class in JackrabbitDLM provides a robust framework for managing distributed file locks over a network. It allows clients to acquire, check, and release locks on shared resources using a JSON-based protocol. The class generates unique IDs for each client, ensuring secure lock ownership. The `Talker` method facilitates communication with the locking server, while the `Retry` and `RetryData` functions handle request retries for reliability. The class supports fundamental operations such as `Lock` and `Unlock`, along with data management functions like `Put`, `Get`, and `Erase`, allowing users to store and retrieve data associated with locked resources. The implementation prioritizes efficiency through retry logic and configurable timeout settings, ensuring smooth operation in networked environments.

## Testing and Example

JackrabbitDLM can be stress-tested using a simulation known as a **Lock War**, which demonstrates the library’s ability to handle extreme contention scenarios. This test aggressively competes for access to a shared resource, simulating worst-case conditions where multiple processes, referred to as **fighters**, initiate simultaneous lock, read, and write operations. The number of fighters is specified at runtime, allowing for controlled scalability of the test. Each fighter operates in either **Retry Mode** (internal to the Locker class), where lock attempts are retried until successful, or **Hyper-Aggressive Mode**, where a single lock attempt is made without retries.  

The simulation launches multiple **Locker** instances—one per fighter—where each process attempts to acquire a lock on a shared resource. If successful, the process retrieves stored data from memory, increments a counter if data exists, and writes the updated value back 25% of the time. If no data is found, it initializes the memory store. This repeated cycle of lock acquisition, reading, and writing places the DLM under significant load, simulating real-world contention where multiple clients compete for limited resources.  

A shell script orchestrates the execution of multiple fighters, each running independently to maximize stress on the DLM. The number of fighters and the mode of operation are passed as parameters, allowing for dynamic test configurations. Performance metrics are collected, including the number of successful and failed lock attempts, read and write operations, and the contention rate—the percentage of failed attempts over total lock requests. The program logs these results along with execution time and process ID, providing valuable insights into the DLM’s efficiency and stability under high-demand conditions. This simulation serves as both a usage demonstration and a testbed for evaluating JackrabbitDLM’s ability to handle concurrent operations at scale.

## Operation Statistics and logging

Here is an example of hourly statistics logged by Jackrabbit DLM.

```TXT
2025-02-18 23:43:11.031693 Jackrabbit DLM 0.0.0.0.105
2025-02-18 23:43:11.278016 In: 1, LLen: 1
2025-02-19 00:00:00.016521 Expired: 1, Get: 1067, GetNF: 2725, In: 376620, LLen: 379766, Lock: 41015, NotOwner: 9812, Out: 310199, Put: 69828, Unlock: 47111
2025-02-19 01:00:00.014042 Expired: 1, Get: 4092, GetNF: 9317, In: 1301771, LLen: 1322889, Lock: 141505, NotOwner: 33289, Out: 1081590, Put: 240788, Unlock: 162472
2025-02-19 02:00:00.010325 Expired: 1, Get: 4121, GetNF: 9659, In: 1352490, LLen: 1359636, Lock: 146719, NotOwner: 35478, Out: 1107906, Put: 249079, Unlock: 168874
2025-02-19 03:00:00.014613 Expired: 1, Get: 4157, GetNF: 9672, In: 1347066, LLen: 1353212, Lock: 145416, NotOwner: 35493, Out: 1101954, Put: 248948, Unlock: 166429
2025-02-19 04:00:00.000166 Expired: 1, Get: 4103, GetNF: 9736, In: 1352315, LLen: 1358381, Lock: 146391, NotOwner: 36779, Out: 1105866, Put: 249839, Unlock: 167633
2025-02-19 05:00:00.000549 Expired: 1, Get: 4118, GetNF: 9778, In: 1365018, LLen: 1371010, Lock: 147318, NotOwner: 38959, Out: 1115560, Put: 251137, Unlock: 168775
2025-02-19 06:00:00.010989 Expired: 1, Get: 4270, GetNF: 9854, In: 1372535, LLen: 1378843, Lock: 148075, NotOwner: 39906, Out: 1121817, Put: 252550, Unlock: 169506
2025-02-19 07:00:00.004938 Expired: 1, Get: 4277, GetNF: 9847, In: 1367887, LLen: 1374004, Lock: 147746, NotOwner: 40022, Out: 1118490, Put: 251635, Unlock: 168910
2025-02-19 08:00:00.004022 Expired: 1, Get: 4311, GetNF: 9896, In: 1376261, LLen: 1382530, Lock: 148470, NotOwner: 40860, Out: 1125207, Put: 252852, Unlock: 169740
2025-02-19 09:00:00.013960 Expired: 1, Get: 4497, GetNF: 9674, In: 1363358, LLen: 1369675, Lock: 145912, NotOwner: 41196, Out: 1115225, Put: 252345, Unlock: 166865
2025-02-19 10:00:00.000065 Expired: 1, Get: 4284, GetNF: 9859, In: 1376318, LLen: 1382643, Lock: 148034, NotOwner: 41545, Out: 1124409, Put: 252264, Unlock: 169259
2025-02-19 11:00:00.008333 Expired: 1, Get: 4306, GetNF: 9908, In: 1381764, LLen: 1387874, Lock: 148939, NotOwner: 41915, Out: 1128352, Put: 253110, Unlock: 170525
2025-02-19 12:00:00.000251 Expired: 1, Get: 4294, GetNF: 9915, In: 1377824, LLen: 1383908, Lock: 149066, NotOwner: 41038, Out: 1126212, Put: 253336, Unlock: 170666
2025-02-19 13:00:00.011316 Expired: 1, Get: 4271, GetNF: 9875, In: 1375984, LLen: 1382428, Lock: 148650, NotOwner: 40790, Out: 1125426, Put: 252493, Unlock: 170186
2025-02-19 14:00:00.006125 Expired: 1, Get: 4210, GetNF: 9790, In: 1364676, LLen: 1370666, Lock: 147551, NotOwner: 39985, Out: 1115293, Put: 251170, Unlock: 168924
2025-02-19 15:00:00.048979 Expired: 1, Get: 4168, GetNF: 9673, In: 1333773, LLen: 1339415, Lock: 143843, NotOwner: 36718, Out: 1090998, Put: 248511, Unlock: 164881
```
