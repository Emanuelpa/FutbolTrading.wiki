# Programming rules

## Laravel Project

### General Rules:
* All the code must be in English (Except for the text in the views).
* Use descriptive and meaningful names for variables, functions, and classes. (avoid names like ~~data1~~).
* Use the camelCase to name the variables and methods.
* Use the Laravel migrations system to create and edit models.
* You must use global imports at the beginning of each code file. Do not use global imports after
* Use descriptive commit messages (e.g., fix: resolve login bug instead of fixed stuff, feat: display all the products ordered by name).
* Create an exclusive branch for each of the functionalities that you have.

### Controllers
* **Controller Name**: You must name the controllers using the 'Controller' word at the end, use PascalCase (Home**Controller**, Product**Controller**, Order**Controller**)
* **Function Name**: do no repeat the controller name in the function name (create~~Product~~, delete~~Product~~).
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
* **Class naming**: The files inside the Models/ folder must be named with the class name using PascalCase. 
* **Attributes coment**: Make sure to include a comment after the class definition and before the fillable attributes array (include the id, created_at and updated_at attributes. The last two only if you are using timestamps()).
* **Fillable**: You must define the "protected $fillable = ['att', ...];"
```
class ClassName extends Model
{
    use HasFactory;

    /**
     * CLASSNAME ATTRIBUTES
     * $this->attributes['id'] - int - contains the product primary key (id)
     *...
     */
    protected $fillable = ['description', 'product_id'];
...
```
* **UseFactory**: if you are using factories to seed the database with fake data, make sure to write the "use HasFactory;" inside the class. If you are not, do not include that line.
* **Eloquent relations**: Implement relationships using Eloquent’s belongsTo, hasMany, or hasOne.
* **Methods**: You must implement all the getters and setters methods for each attribute, except from the setId() method. Do not forget the timestamps() methods.
* **Params and return types**: You must include the type for each param received for the methods. Also, do not forget the return types. Here is an example of how you can define these methods:
```
public function getDescription(): string
    {
        return $this->attributes['description'];
    }

    public function setDescription(string $desc): void
    {
        $this->attributes['description'] = $desc;
    }
```

### Routes
* **Format**: You must use the String-Based routes definition for each route.
```
//Example
Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');
```
* **Names**: define a name for each route using the standard "section.methodname". Use those names to refer to them within views or controllers.
* **Controllers**: each route must be associated to a controller.
* **URLS**: use descriptive and simple names for the URLS definition.
* **HTTP methods**: do not forget to use the post, delete, get methods depending on the context.
* Do not use logic inside the routes. You must use the routes only to refer to a controller.



### Views
* **Blade extension**: You must use.blade.php for all views.
* **Getters**: Access object attributes via getters.
* **Layouts**: All views should extend layouts.app, except for admin views, which extend layouts.admin.
* **CSS**: Admin-specific styles belong in admin.css, and application-wide styles in app.css.
* **Use translations**: Display text using the lang function, except when content is extracted from a variable.
* **HTML tabulation**: do not forget that the max spaces per indentation for HTML files is max 2.