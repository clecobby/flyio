
I prompted an llm to give me an api exposing the requested url in a controller.. I then asked it to get the api from the fly io documentation to get the query for the requested information . It created an http call for the   keys we were looking for. I asked the llm if it can get it from the instance metadata, instead of an http call.  It then showed me fly io exposes some of the information of the instance that you can call from environment . The createdAt was the only one not present so I had to implement http Api calls to get that information . 
I had to create token for each project and add to the project using fly secrets set FLY_API_TOKEN=token. After that the python was able to get the createdAt. I then did it for the node application.  The elixir seems not to be working . Added more logs to see what is happening when I call the endpoint .. chat configured it to call http://_api.internal:4280.. which was giving me this error :::::  Fly API URL: "http://_api.internal:4280/v1/apps/179030-phoenix/machines/2870760f679dd8"
13:46:56 Fetch created_at failed: {:error, %Req.TransportError{reason: :nxdomain}}

Changed it to https://api.machines.dev and now I’m getting the response for the createdAt. All applications were containarized and deployed using fly launch… then fly deploy for updates.
Created different repos for the projects , but to put one writeup on it, I’m moving all to one repo.. 

