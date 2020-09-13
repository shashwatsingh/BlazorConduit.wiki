## BlazorConduit

Welcome to BlazorConduit. It is an application is written in C# and uses Blazor WebComponents library to run C# on the client browsers. 

In addition, it uses [Fluxor](https://github.com/mrpmorris/fluxor), a Flux/Redux library. You can read more about [Flux](http://facebook.github.io/flux/) [here](https://medium.com/swlh/the-case-for-flux-379b7d1982c6) and also about [Redux](https://redux.js.org/introduction/getting-started) since similar ideas are used here.


### Application overview

This application allows people to read articles that different users have writter
in the application. Reading an article doesn't require registration but writing 
does. The server-side functions -- persistence, roles, registration, etc. -- are
done via an external service; client-side functions are implemented in this codebase.

You can also find [screenshots](./Screenshots) of different pages in the application.

### Getting started

Running the application locally is fairly simple. You have to clone the source code
into a folder and run. Since this application acts as a client, it requires
internet connectivity for running properly and JavaScript should be enabled in the 
browser.

#### Running from the command-line

1. Clone/fork this repository
1. Ensure you have the latest version of the .NET Core SDK installed (make sure you
   have the version used within global.json)
1. cd into the BlazorConduit.Client project folder and run `dotnet watch run`
1. The application should now be serving to https://localhost:5001

#### Running from Visual Studio

1. Clone/fork this repository
1. Ensure you have the latest version of the .NET Core SDK installed (make sure you
   have the version used within global.json)
1. Open `BlazorConduit.sln` file in Visual Studio 2019.
   Ensure that you have `BlazorConduit` as active profile (there is a dropdown button
   when clicking on "Run" that allows changing from IIS Express to other profiles).
