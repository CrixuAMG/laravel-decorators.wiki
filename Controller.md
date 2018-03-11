Within your controller, add the following, and replace ExampleContract with the name of your contract (for example, UserContract).
```php
use App\Contracts\ExampleContract;

class ExampleController extends Controller
{
	private $repository;

	public function __construct(ExampleContract$repository)
	{
		$this->repository = $repository;
	}

	public function index()
	{
		// Retrieve the users
		$users = $this->repository->index(request()->input('page') ?? 1);
		// Return the resource collection
		return response()->json(['users' => $users]);
	}
}
```

Using the repository property within the controller now redirects your data through your defined decorators!