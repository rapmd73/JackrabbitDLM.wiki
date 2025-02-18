# JackrabbitDLM Wiki

## Overview
JackrabbitDLM is a Distributed Lock Manager (DLM) designed to manage locks and temporary data storage in a networked environment. It operates as a daemon, listening on a specified port for incoming requests in JSON format. These requests can include actions such as locking, unlocking, retrieving, storing, and erasing memory references. The system ensures that lock ownership is maintained by associating each lock with a unique ID, preventing unauthorized access. If a lock expires or is explicitly released, it becomes available for reassignment. The program logs all actions for auditing and debugging purposes. By leveraging a non-blocking socket interface, JackrabbitDLM efficiently handles multiple simultaneous connections, making it suitable for distributed applications requiring concurrency control and temporary state management.

## Features
- **Distributed Lock Management:** Ensures resource locking across multiple clients.
- **Temporary Data Storage:** Supports storing and retrieving data with expiration control.
- **Concurrency Control:** Handles multiple simultaneous requests using non-blocking sockets.
- **Logging and Auditing:** Maintains detailed logs of all operations.
- **Security and Ownership Control:** Prevents unauthorized access to locked resources.

## How It Works
1. **Listening for Requests:** The daemon listens on a specified port for incoming JSON-formatted requests.
2. **Processing Payloads:** Each request contains an action (Lock, Unlock, Get, Put, Erase) and relevant parameters such as ID, FileName, and Expiry.
3. **Lock Management:** 
   - New locks are assigned to the requesting ID.
   - Expired locks are reset and reassigned.
   - Unauthorized unlock or modification attempts are denied.
4. **Data Storage:**
   - `Put` stores data with an expiration time.
   - `Get` retrieves stored data if the requesting ID owns it.
   - `Erase` removes stored data upon owner request.
5. **Logging and Monitoring:** All actions are logged with timestamps and request details.
6. **Non-blocking Operation:** The system handles multiple connections simultaneously without blocking, improving efficiency in distributed environments.

## JSON Request Examples
- **Lock a Resource:**
  ```json
  { "ID":"DEADBWEEF", "FileName":"testData", "Action":"Lock", "Expire":"300" }
  ```
- **Unlock a Resource:**
  ```json
  { "ID":"DEADBWEEF", "FileName":"testData", "Action":"Unlock" }
  ```
- **Store Data:**
  ```json
  { "ID":"DEADBWEEF", "FileName":"testData", "Action":"Put", "Expire":"300", "DataStore":"Blah" }
  ```
- **Retrieve Data:**
  ```json
  { "ID":"DEADBWEEF", "FileName":"testData", "Action":"Get" }
  ```
- **Erase Data:**
  ```json
  { "ID":"DEADBWEEF", "FileName":"testData", "Action":"Erase" }
  ```

## Usage
To start the JackrabbitDLM service, run the script with an optional host and port:
```sh
./JackrabbitDLM.py [host] [port]
```
By default, it binds to all interfaces (`0.0.0.0`) and listens on port `37373`.

