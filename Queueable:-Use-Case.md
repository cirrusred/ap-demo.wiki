# Developer Code Challenge
A Case has been updated to be closed. When a Case is closed, the workforce planning team need to be notified to ensure they are correctly tracking Case closures and new work assignments. This is currently handled by an API call to the workforce management platform.

The environment is a relatively high volume environment with roughly 200 Case closures per minute. The API recently has had some performance issues and every now and again it times out.

It’s not necessary for the API to be called immediately after the case is closed, as long as the workforce management platform is notified within the day. 

The case should be updated with the secretKey returned from the API.


### Workforce Planning API
**Endpoint**: {to be confirmed}
**Method**: POST
**Body params**:
id: the case id
agentid: the id of the agent that performed the closure

**Available Responses**:

_Error Response:_
500
{"success":false,"error":"error message"}

_Success Response:_
200
{"success":true,"secretKey":"secret key"}
