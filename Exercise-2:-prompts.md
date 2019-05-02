Create a prompt in collection.json
Create a schema.json file at src/hello-world/schema.json.
Add a new properties top-level property.
Within that object, define a name property.
Set the type property value to string.
Provide a description property and value.
Provide the prompt text via the x-prompt property.
Here is an example of a string prompt:

{
  "properties": {
    "name": {
      "type": "string",
      "description": "The name of the person to 👋 to.",
      "x-prompt": "What is the name of the person you want to say hi to?"
    }
  }
}
Next, add an enum prompt such as the one below

{
  "properties": {
    "fileExtension": {
      "enum": ["ts", "html", "css", "spec.ts"],
      "description": "The file extension type",
      "default": "ts",
      "x-prompt": "Select a file type extension"
    }
  }
}
Connect the Schematic Schema
In order utilize prompts, you need tell the CLI which schema to use.

Open the src/collection.json file and under factory add a schema property that points the the schema file you just edited.
"factory": "./hello-world/index#helloWorld",
"schema": "./hello-world/schema.json"
Define an Interface
Open the src/hello-world/index.ts file and define a new HelloWorldOptions interface.
The interface should have name and fileExtension members that are both of type string.
Modify the helloWorld function to replace the any type for the _options argument with the new HelloWorldOptions interface.
Modify the tree.create method
Read the prompt value from the _options and interpolate the values in the file name and content arguments to tree.create()
return tree.create(`${_options.name}.${_options.fileExtension}`, `<p>Hi, ${_options.name}!<p>`)
Build the project
npm run build
Execute the hello-world schematic using the CLI
schematics .:hello-world --dry-run=false
You should see a file add to the root directory with the name and fileExtension type you entered.