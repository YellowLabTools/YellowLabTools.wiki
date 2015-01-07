The API is RESTful and is hosted on `http://yellowlab.tools/api`. You can call it from any language able to send an HTTP request, or from a browser (CORS allowed).

## Launch a run

```
POST http://yellowlab.tools/api/runs
```
The parameters are sent in the body as JSON. For this, your need to:
- add this header `Content-Type: application/json`
- send the parameters in the body in JSON. Please check you are sending valid JSON, otherwise you will receive a SyntaxError message.

**Body parameters example:**
```json
{
    "url": "http://www.google.com",
    "waitForResponse": true
}
```

#### Parameters

##### url [String]
The URL of the page you want to test (mandatory). 
If no protocol is specified, `http://` will automatically be added.

#### waitForResponse [Boolean]
This API request can work in two modes. 
With `waitForResponse` set to true (default), it will wait until the test is finished, then send a 302 redirect to the result route for the run (GET http://yellowlab.tools/results/abc123). You might need to configure your HTTP request manager to follow redirects. 
With `waitForResponse` set to false, the request will respond instantly with a runId. You will then be able to request the run's status (position in queue). See 

## Check the status of a run



## Retrieve the results of a run



## Anti flood

To avoid abuse and keep the service free for everyone, the API will block your IP if you launched more than 50 runs in the last 24h. 
If you have a good reason, please email me so i can give you an api-key. You can also create and host [your private instance](https://github.com/gmetais/YellowLabTools/wiki/Install-your-private-server).
