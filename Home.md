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

Here is an example of hourly statistics logged by Jackrabbit DLM and the meaning of each item:

   - **AIn**, active (current) incoming requests
   - **ALock**, active (current) locks 
   - **AOut**, active outbound (current) requests
   - **Erased**, data items erased in the last hour with the .Erase() function
   - **ExpiredData**. data items that were remove from expiration
   - **Expired**, locks that were freed from expiration
   - **Get**, requests to get data processed over the last hour
   - **GetNF**, requests to get data, but is not found, eith through expiation of not initialized yet.
   - **In**, inbound requests processed over the last hour
   - **Lock**, lock requests processed over the last hour
   - **NotOwner**, requests that failed because the lock was owned by another process
   - **Out**, outbound requests processed over the last hour
   - **PutNew**, new data items added to the DLM
   - **PutUpdate**, data items that had their contents updated.
   - **Unlock**, unlock requests processed over the last hour

```TXT
2025-02-19 18:13:14.843674 Jackrabbit DLM 0.0.0.0.125
2025-02-19 18:13:15.377045 AIn: 1, In: 1
2025-02-19 19:00:00.005473 AData: 3, AIn: 1, ALock: 2, AOut: 1, ExpiredData: 177257, Get: 3356, GetNF: 7451, In: 1415544, Lock: 112582, NotOwner: 26441, Out: 951660, PutNew: 177260, PutUpdate: 15706, Unlock: 129052
2025-02-19 20:00:00.000622 AData: 1, AIn: 1, ALock: 3, AOut: 1, ExpiredData: 227614, Get: 4069, GetNF: 9606, In: 1814901, Lock: 144513, NotOwner: 33928, Out: 1216444, PutNew: 227612, PutUpdate: 20001, Unlock: 165238
2025-02-19 21:00:00.007723 AData: 2, AIn: 1, ALock: 4, AOut: 1, ExpiredData: 227645, Get: 4210, GetNF: 9572, In: 1816164, Lock: 144134, NotOwner: 34793, Out: 1217352, PutNew: 227646, PutUpdate: 20035, Unlock: 164998
2025-02-19 22:00:00.005556 AData: 3, AIn: 1, ALock: 4, AOut: 1, ExpiredData: 226971, Get: 4661, GetNF: 9395, In: 1793838, Lock: 141779, NotOwner: 33407, Out: 1202452, PutNew: 226972, PutUpdate: 19582, Unlock: 162150
```
