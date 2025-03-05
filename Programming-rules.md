# Programming rules

## Laravel Project

### General Rules:
* All the code must be in English (Except for the text in the views).
* Use descriptive and meaningful names for variables, functions, and classes. (avoid names like ~~data1~~).
* Use the camelCase to name the variables and methods.
* Use descriptive commit messages (e.g., fix: resolve login bug instead of fixed stuff, feat: display all the products ordered by name).
* Create an exclusive branch for each of the functionalities that you have.

### Controllers
* **Controller Name**: You must name the controllers using the 'Controller' word at the end, use PascalCase (Home**Controller**, Product**Controller**, Order**Controller**)
* **Function Name**: do no repeat the controller name in the function name (create~~Product~~, delete~~Product~~). Use camelCase.
* **Function Return Type**: You must declare the return type of every function.
* **Params Type**: You must declare the type of every method param.
* **Reusable Logic**: do not implement reusable code (like validations) in any method. Use the controllers just to assing responsabilities. Avoid using complex logic, use the controllers to delegate this logic to specific classes, such as service classes, repositories, or helper classes.
* **Responsability**: Each controller should only contain functions responsible for handling the logic of a specific type. For example, use the UserController solely for managing user-related views and requests (delete, create, update, show). Your functions should focus on a single specific task—completely avoid implementing logic unrelated to the current method. Keep it simple.
* **ViewData**: If you want to send any info to the view, you must create an associative array and send the data using this structure. Here you have an example of how you can create that array

```
$viewData = [
     'title' => 'About us - Online Store',
     'subtitle' => 'About us',
     'description' => 'This is an about page ...',
     'author' => 'Developed by: Pepito',
    ];
return view('view')->with('viewData', $viewData)
```
* **echo and dd**: Do not use echo or dd().

### Models

### Routes

### Views