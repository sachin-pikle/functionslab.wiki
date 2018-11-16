## Context

| Task  | Command  |
| :--- | :--- |
| List Context  | `fn ls context` |
| Use Context  | `fn use context workshop` |
| Inspect Context  | `fn inspect context workshop` |

## Apps

| Task  | Command  |
| :--- | :--- |
| Create App  | `fn create app ws-<NNN>-app --annotation oracle.com/oci/subnetIds='["<replace-with-public-subnet-ocid>"]' --syslog-url tcp://<your-papertrail-syslog-endpoint>` |
| List Apps  | `fn list apps`  |
| Inspect Apps  | `fn inspect app ws-<NNN>-app`  |
| Update App  | `fn update app ws-<NNN>-app --syslog-url tcp://<your-new-papertrail-syslog-endpoint>`  |

## Function Boilerplate with Triggers

| Task  | Command  |
| :--- | :--- |
| Generate Function Boilerplate  | `fn init --runtime node --trigger http node-fn`  |

## Deploy App/Function

| Task  | Command  |
| :--- | :--- |
| Auth Token  | If you haven't yet, create your auth token from the OCI console > User settings > Auth tokens screen.  |
|   | Make a note of the Auth token, you won't see it again on the OCI console  |
| Docker Login  | `docker login phx.ocir.io`  |
|   | `username: oracle-serverless-devrel/workshop-<NNN>`  |
|   | `password: <your-auth-token>`  |
|   | Note: Ensure you are logged in to OCIR before running `fn deploy`  |
|   | Note: Ensure you are NOT be on VPN and do NOT have proxy servers while running `fn deploy`  |
| Deploy App/Fn  | `fn -v deploy --app ws-<NNN>-app --no-bump --no-cache`  |


## Functions (List, Inspect, Invoke, Update) 

| Task  | Command  |
| :--- | :--- |
| List Functions | `fn list functions ws-<NNN>-app`  |
| Inspect Function  | `fn inspect function ws-<NNN>-app node-fn`  |
| Invoke Function  | `fn invoke ws-<NNN>-app node-fn --display-call-id`  |
| Update Function  | `fn update fn ws-<NNN>-app node-fn --timeout 120 --memory 256`  |


## Triggers (List, Inspect, Invoke) 

| Task  | Command  |
| :--- | :--- |
| List Triggers | `fn list triggers ws-<NNN>-app`  |
| Inspect Trigger  | `fn inspect trigger ws-<NNN>-app node-fn node-fn-trigger`  |
| Invoke Function  | `fn invoke ws-<NNN>-app node-fn --display-call-id`  |


## Delete (Trigger, Function, App) 

| Task  | Command  |
| :--- | :--- |
| Delete Trigger | `fn delete trigger ws-<NNN>-app node-fn node-fn-trigger`  |
| Delete Function | `fn delete function ws-<NNN>-app node-fn`  |
| Delete App | `fn delete app ws-<NNN>-app`  |