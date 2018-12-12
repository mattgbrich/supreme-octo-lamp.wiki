## Reason
This repo was created to test two potential data models for use in the jsonschema-form and forms apps. We began the project using the [react-schema-form](https://github.com/networknt/react-schema-form) library to provide a way to dynamically generate forms from saved data. As we've been getting deeper into development, there have been concerns with this approach possibly not being robust enough to support our needs. An idea for an alternate custom data format came up, and it was decided to research these two models to determine which would best support our needs as we move forward.

### react-schema-json

This library is a port of an anglularJS library which is based on JSON Form, an attempt to standardize a model for generating forms based on a JSON schema. While good at rendering a form based on a set schema, there are a few limitations and issues that its use would pose to our apps:

1. The angularJS library it is based on was designed to generate forms that were defined by a developer in angular code. This limits it's usability for our needs of user created forms. Many of it's features will not work for our needs.

2. There is a standard that has been worked on for JSON schema forms, but the react-schema-json library does not fully implement the standard, so we would not be able to rely on the standard for reference on the tool. The only way to reference what is implemented and what is not is to look in the source code. Several key elements we will need, such as user defined placeholders, have not yet been implemented. 

3. The angularJS library appears to have largely been abandoned by it's developers in favor of new tools: [Assimilate](https://github.com/jsonschema/assimilate) and [json-schema-form-core](https://github.com/json-schema-form/json-schema-form-core). Unfortunately, neither of these new tools appears to be gaining traction; they have not had any new development in over a year. 

4. There is a bug in the source code that prevents custom mappings from working. In order to use anything besides the default elements, we would need to either open an issue in the repo and attempt to provide a PR to fix it in source, or fork the repo and create our own version that contains a fix. It is concerning that this bug seems to have been there from the start, and nobody has ever discovered it. It appears this is not a commonly used feature, and, because of that, it is unknown what other issues we may face after fixing this first bug. 

5. The library uses two key components - an object containing definitions of the form elements (schema), and an array defining the order these elements will be rendered in the UI (form). The key of each element in the schema corresponds to a string used in the form list. This presents some difficulty to us when allowing users to generate new content. We would need to develop some system for generating these keys for each user defined field. When a form is being submitted, the component sends the key, along with the value for that key. So these keys are what we will have access to to reference the users data after submission. This means we won't be able to use generic ID's as keys; they will have to be something recognizable to the user. We could use the label entered by the user, convered to camel case, as a key. But this also presents difficulty in that we will need to figure out what to do with the key when the user _changes_ their label. 

### Custom Form Schema

The idea for our custom form schema is to define a schema for each form element type. This schema would be an object defining all of the properties of that specific form element. When a user creates a form, we would generate an array of these objects - one for each form element the user defines, in the order the user designates in the UI. On render, we would iterate over this array and pass the schema to a custom component that would render the appropriate element based on the schema definition. 

This approach solves a few issues for us:

1. It allows us to have complete control over the data. This means we can support whatever functionality we need to, specific to our app. 

2. We can generate ID's for each schema, which means we can reference by ID instead of string matching when querying data, and we no longer have any problem with generating or updating keys for the field.

3. We will not be dependent on an external library that is not fully implemented. We won't be bound by its limitations.

4. We can define our own standards and documentation, making it easier for our developers to understand how the tool works.

There are a few drawbacks to this approach:

1. There will be more code to write. The code in the jsonschema-form app will need to be refactored, and we will need to create the components to be rendered for each form element type. There is an example of these in the prototype app.


### Data considerations. 
The format of and method of storing our data should be considered. If we continue to use the approach of storing these in our DB as strings, and parsing them on request, then the front end will need to be the source of the data models, and we will need to maintain these there. 

This means we won't be able to take advantage of DB management tools such as versioning to easily update our models. If the model in the front end needs to change, we have no way of updating existing user data. 

For example: Say we have a multiple choice element that supports multiple choices on a single row, and we define it's model like this:
```javascript
multChoice = {
  name: '',
  choices: [{id: 1}, {id: 2}, {id: 3}]
};
```

Then we later receive a feature request to allow users to define rows and which choice they want displayed in each row. So we change the model like so:

```javascript
multChoice = {
  name: '',
  choices: [[{id: 3}], [{id: 1}], [{id: 2}]]
};
```

Now we can support the feature request, but in the DB, all existing multChoice elements are strings like so:

```javascript
"{name:'',choices:[{id:1},{id:2},{id:3}]"
```

We can't perform a simple migration to update this existing user data, and it will cause the app to crash because it's format is different from what the front end expects to see. 


The best approach would be for us to define these form element models in our DB, and define their structure there. This would give us better control over our data to allow us to query and make updates and migrations as needed. It would also provide clearer documentation of the expected data models for developers. 

If we don't use that approach, we will need to be very careful about how we implement our data models, because they will not be easily changed once user data has been created. 


## Conclusion

The react-schema-form library lacks core functionality that will be critical for us to implement the requirements of these apps. It does not adhere to the standard, and lacks documentation, leaving us to dig through its source code to figure out what is implemented and what is not. It contains concerning bugs that we will need to resolve in order to make it work. Its method of using the schema key as an identifier in the form presents complexity and problems for us to solve in order to allow users to identify their data and define their forms. The angularJS library it is based on was intended for use with developer defined form schemas in code. It was not intended for dynamically created forms by users in a UI.

Though the custom format presents data model considerations, it at least gives us flexibility to define these models ourselves. The react-schema-form library gives us no flexibility; it provides a set API and model that we would need to adhere to. Unfortunately, it's model and API don't work well for our needs. 

The Custom approach solves these problems by giving us total control over every piece. We can define the elements exactly the way we need to, and we can expand on them to provide further functionality as needed. There will be some refactoring and extra code that needs to be written in the short term, but in the long term it will provide better documentation for developers to work more efficiently, and better scalability to adapt to future product requirements. 