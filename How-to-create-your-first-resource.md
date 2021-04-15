## Creating the resource folder

To create your first resource, you need to create a new folder in your server `resources` directory.
The name of that directory will be your resource name.

## `resource.cfg`

Create a `resource.cfg` in the folder you just created and copy the following text into the file:
```yaml
type: as,       # Specifies that this resource uses AngelScript
main: main.as   # Specifies the main file that will be executed when your resource is started
```

This file is the main configuration file for your resource, and specifies its type (in our case `as`) and the main file.

## The main resource file

Next, create a `main.as` file in the same directory. That file will be the file loaded by the module when your resource is started,
so your AngelScript code goes into that file.
Copy the following simple code into the file:
```angelscript
void Start()
{
    alt::Log("Resource started!");
}
```
This code will show the message `Resource started!` in the console, when the resource is started.

## Add the resource to your `server.cfg`

To load your resource when the server starts, you need to add it into the `resources` array of your `server.cfg` file
in the main directory of the alt:V server.
The resources array should look something like this:
```yaml
resources: [
  MyResource
]
```
Where `MyResource` is replaced with the name of the folder you created at the start of this tutorial.

## Start the server and test it

Now you can test if it worked. Start your server by using `./altv-server` and check if the message `Resource is started!`
is displayed in the console.

> If you don't get any error but also don't see the message, make sure that you correctly added the resource name to the `resources` array in the `server.cfg`.

> If you get an error saying `Failed to start resource RESOURCENAME unknown type as`, make sure the AngelScript module is correctly loaded.