# Example code for squirrel script

```squirrel
local request = ::SqHTTP.GetRequest();
request.setURL("url here");
request.setTag("tag here");
request.sendGet();

// Event callback
SqCore.On().HTTPResponse.Connect(this, function(reqTag, url, statusCode, text)
{
	SqLog.Inf("Data received for request with tag " + reqTag);
});