# PHPSaasWrapper

## Step 1 - Installation:

### Step 1.1

Install Laravel framework. The following command will install the latest version of Laravel with the project name LaravelDefault.

````

composer create-project laravel/laravel LaravelDefault

````

### Step 1.2

Download Zip from [PHPSaasWrapper Git repo](https://github.com/EonConsulting/PHPSaasWrapper).

## Step 2 - Configuration:

### Step 2.1

Create a folder called `"Packages"` inside of the root of the Laravel project.

### Step 2.2

Paste the folder from the Git repo (Step 1.2) inside the `Packages` folder.

### Step 2.3

Inside the root Laravel project, open the composer.json file.
In that file, look for: 

````

"autoload" : {
    "psr-4": {
        ...

````

Inside of the `psr-4` tag, load the following: 

````

"EONConsulting\\PHPSaasWrapper\\": "Packages/PHPSaasWrapper/src"

````

Just as above, except in the components composer.json file:

````

"EONConsulting\\PHPSaasWrapper\\": "src/*"

````

### Step 2.4 - Use as a global function instead of by namespace (Optional) 

Under the `psr-4` but still inside of the `autoload` if the array `files` does not exist, create it like this:

````

"files": [
    ...
]

````

And enter into it:

````

"Packages/PHPSaasWrapper/src/EONConsulting/phpsaaswrapper/functions.php"

````

And again, in the components composer.json file:

````

"src/EONConsulting/phpsaaswrapper/functions.php"

````


## Step 3 - Registering the Service Provider

### Step 3.1

Open up `config/app.php`. In the `providers` array, enter the following:

````

EONConsulting\PHPSaasWrapper\Providers\PHPSaasWrapperServiceProvider::class,

````

### Step 3.2

In the same file, in the `aliases` array, enter:

````

'PHPSaasWrapper' => \EONConsulting\PHPSaasWrapper\Facades\PHPSaasWrapper::class,

````

## Step 4 - The Finale

In the command line / terminal, enter the following command in the root of the Laravel project:

````

composer dump-autoload -o

````

## Testing

Let's see this in action. Go to `routes/web.php` and where it says `return view('welcome');` replace that with 

````

echo PHPSaasWrapper::output(); 
// or
echo phpsaaswrapper()->output(); // if you did step 2.4
 
 ````
 
 To test this out, go to the URL for this Laravel site.
 
 You should now see the result "Hello World" being printed out to the screen.