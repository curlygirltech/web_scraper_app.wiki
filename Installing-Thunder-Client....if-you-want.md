## Thunder Client

You don't have to install this, unless you also want to use it to test API and debug. (You could use Postman, since you already have that install) I am installing it on the backend to test and debug since I can do all the testing and debugging through one extension.

To install, [go here](https://www.thunderclient.com) or in VsCode, click on extensions and type "Thunder Client" and install.

Thunder Client is a popular Visual Studio Code extension that facilitates API testing and debugging. It provides a user-friendly interface for making HTTP requests and viewing the responses, allowing developers to easily test APIs, examine headers, and inspect JSON/XML payloads. Thunder Client offers features such as environment variables, request history, and the ability to save and organize requests for efficient development workflows.

To check that it works, after installing, click on lightening bolt on sidebar which will open the Thunder Client. Then, click "New Request", which is located at the top of sidebar. Then, inside the input, type 'http://localhost:5100/' for backend server (whatever url you have for frontend) and hit send. You should have already started the server, 'npm run dev' in the CLI. If you've done that, then you should see a response below with status 200 and the response.
