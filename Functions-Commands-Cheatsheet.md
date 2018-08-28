## Context

| Task  | Command  |
| :--- | :--- |
| List Context  | `fn ls context` |
| Use Context  | `fn use context workshop` |

## Apps

| Task  | Command  |
| :--- | :--- |
| Create App  | `fn create app workshop-<NNN>-app --annotation oracle.com/oci/subnetIds='["ocid1.subnet.oc1.iad.aaaaaaaah2hbng6hb4lvnaqfmenqlejmp677vojolwcablnp4rjbikgrn5ja"]'` |
| List Apps  | `fn list apps`  |
| Inspect Apps  | `fn inspect app workshop-<NNN>-app`  |

## Function with Triggers

| Task  | Command  |
| :--- | :--- |
| Create Function  | `fn init --runtime node --trigger http node-fn`  |

## Deploy App/Function

| Task  | Command  |
| :--- | :--- |
| Auth Token  | If you haven't yet, create your auth token from the OCI console > User settings > Auth tokens screen.  |
|   | Make a note of the Auth token, you won't see it again on the OCI console  |
| Docker Login  | `docker login iad.ocir.io`  |
|   | `username: oracle-serverless-devrel/workshop-<NNN>`  |
|   | `password: <your-auth-token>`  |
|   | Note: Ensure you are logged in to OCIR before running `fn deploy`  |
|   | Note: Ensure you are NOT be on VPN and do NOT have proxy servers while running `fn deploy`  |
| Deploy App/Fn  | `fn -v deploy --app workshop-<NNN>-app --no-bump`  |
|   | Note: Redeploy currently fails as UpdateTrigger fails. If you get this error, delete the trigger and deploy the app again  |

## Triggers (List, Inspect, Invoke) 

| Task  | Command  |
| :--- | :--- |
| List Triggers | `fn list triggers workshop-<NNN>-app`  |
| Inspect Triggers  | `fn inspect trigger workshop-<NNN>-app node-fn node-fn-trigger`  |
| Invoke Function  | `fn -v invoke workshop<NNN>-app node-fn`  |
|   | `{"message":"Failed to pull image 'iad.ocir.io/oracle-serverless-devrel/workshop-<NNN>/node-fn:0.0.1': unknown: Anonymous users are only allowed read access on public repos"}`  |
|   | `Fn: Error calling function: status 500`  |
| Make Docker Repo Public  | On the OCIR console, mark your repo (created by Fn deploy) as public: `iad.ocir.io/oracle-serverless-devrel/workshop-<NNN>/node-fn:0.0.1`  |
|   | Invoke the function again and it will work!  |


## Delete (Trigger, Function, App) 

| Task  | Command  |
| :--- | :--- |
| Delete Trigger | `fn delete trigger workshop-<NNN>-app node-fn node-fn-trigger`  |
| Delete Function | `fn delete function workshop-<NNN>-app node-fn`  |
| Delete App | `fn delete app workshop-<NNN>-app`  |


## [Deprecated] Function with Routes 

| Task  | Command  |
| :--- | :--- |
| Create Function | `fn init --runtime node node-r-fn`  |


## [Deprecated] Routes (List, Inspect, Invoke) 

| Task  | Command  |
| :--- | :--- |
| List Routes  | `fn list routes workshop-<NNN>-app`  |
| Inspect Routes  | `fn inspect routes workshop-<NNN>-app /node-r-fn`  |
| Invoke Function  | `fn -v call <your-username>-app /node-r-fn`  |

## [Deprecated] Delete (Route) 

| Task  | Command  |
| :--- | :--- |
| Delete Route | `fn delete route <your-username>-app /node-r-fn`  |
