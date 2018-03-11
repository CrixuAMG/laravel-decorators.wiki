Within your controller, add the following, and replace CONTRACT with the name of your contract (for example, UserContract).
```php
use App\Contracts\CONTRACT;

class ExampleController extends Controller
{
	private $repository;

	public function __construct(CONTRACT $repository)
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