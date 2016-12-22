#Templating API Responses

##Setting up the template
We have provided a handy method for providing templates to render on use of an API endpoint.

First, take note of the lowest endpoint name.

````
api_uses' => [
    'courses' => [
        'courses',
        'faculty',
        'fields',
    ],
    'facts' => [
        'recipes',
        'menus',
        'facts'
    ],
    'maps' => [
        'buildings'
    ]
],
````

in this case the template keys would be:

````
'courses' => '',
'faculty' => '',
'fields' => '',
'recipes' => '',
'menus' => '',
'facts' => '',
'buildings' => '',
````

Inside of the API Key in `Config.php`, create a `templates` array if it does not already exist.

````
'cs50' => [
    'templates' => []
````

Inside of the `templates` key, add the template keys from above:

````
'templates' => [
    'courses' => '',
    'faculty' => '',
    'fields' => '',
    'recipes' => '',
    'menus' => '',
    'facts' => '',
    'buildings' => '',
]
````

Now create your template files inside of your resources/views/ folder. 
*NOTE* These templates need to be inside `resources/views/templates/<api-key-from-config>`, eg: `resources/views/templates/cs50`.

Then just make sure that whatever template you create, you use the exact same name (case sensitive) inside the `templates` array.

So if you created a template to render a course called `_course.blade.php`, then you need add the filename `_course` to the `templates` array.

````
'templates' => [
    'courses' => '_course',
````

##Getting data inside of the template

The data passed from the api will be passed through in a variable called `$response`. So if your API passed through a name and email with each item, access them like this:

````
$name = $request->name;
$email = $request->email;
````