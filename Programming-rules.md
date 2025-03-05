# Programming rules

## Laravel Project

### Controllers
* **Controller Name**: You must name the controllers using the 'Controller' word at the end, use PascalCase (Home**Controller**, Product**Controller**, Order**Controller**)
* **Function Name**: do no repeat the controller name in the function name (create~~Product~~, delete~~Product~~). Use camelCase.
* **Function return type**: You must declare the return type of every function.
* **Params type**: You must declare the type of every method param.
* **Reusable Logic**: do not implement reusable code (like validations) in any method. Use the controllers just to assing responsabilities. Avoid using complex logic, use the controllers to delegate this logic to specific classes, such as service classes, repositories, or helper classes.
