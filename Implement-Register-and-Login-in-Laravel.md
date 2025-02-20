Got it! We'll implement JWT authentication with quick sign-up and Google OAuth authentication in your Laravel API. Here's the plan:

1. Install Required Packages
We'll use Laravel JWT (tymon/jwt-auth) for token-based authentication and Laravel Socialite for Google authentication.
Run the following commands:
```
composer require tymon/jwt-auth
composer require laravel/socialite
php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"
php artisan vendor:publish --tag=socialite
php artisan migrate
```

2. Configure JWT in Laravel
In config/app.php, add:
```
'providers' => [
    Tymon\JWTAuth\Providers\LaravelServiceProvider::class,
],
'aliases' => [
    'JWTAuth' => Tymon\JWTAuth\Facades\JWTAuth::class,
    'JWTFactory' => Tymon\JWTAuth\Facades\JWTFactory::class,
],

```

Then, generate a secret key:
```
php artisan jwt:secret
```


3. Create Authentication Controller
Run:
```
php artisan make:controller AuthController
```

This controller will handle:
User registration (quick sign-up)
Login with email & password
Google authentication
JWT token handling

4. Implement JWT User Authentication
Modify app/Models/User.php:
```
use Tymon\JWTAuth\Contracts\JWTSubject;

class User extends Authenticatable implements JWTSubject
{
    use HasFactory, Notifiable;

    protected $fillable = [
        'name', 'email', 'password', 'google_id'
    ];

    public function getJWTIdentifier()
    {
        return $this->getKey();
    }

    public function getJWTCustomClaims()
    {
        return [];
    }
}
```

5. Implement AuthController
Modify app/Http/Controllers/AuthController.php:
```
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Tymon\JWTAuth\Facades\JWTAuth;
use Laravel\Socialite\Facades\Socialite;

class AuthController extends Controller
{
    // User Registration
    public function register(Request $request)
    {
        $user = User::create([
            'name' => $request->name,
            'email' => $request->email,
            'password' => Hash::make($request->password),
        ]);

        return response()->json([
            'token' => JWTAuth::fromUser($user),
            'user' => $user,
        ]);
    }

    // User Login
    public function login(Request $request)
    {
        $credentials = $request->only('email', 'password');

        if (!$token = JWTAuth::attempt($credentials)) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }

        return response()->json([
            'token' => $token,
            'user' => auth()->user(),
        ]);
    }

    // Google Authentication Redirect
    public function redirectToGoogle()
    {
        return Socialite::driver('google')->stateless()->redirect();
    }

    // Handle Google Authentication Callback
    public function handleGoogleCallback()
    {
        $googleUser = Socialite::driver('google')->stateless()->user();

        $user = User::updateOrCreate(
            ['email' => $googleUser->getEmail()],
            [
                'name' => $googleUser->getName(),
                'google_id' => $googleUser->getId(),
                'password' => Hash::make(uniqid()), // Random password
            ]
        );

        return response()->json([
            'token' => JWTAuth::fromUser($user),
            'user' => $user,
        ]);
    }
}
```

6. Define Routes for Authentication
Modify routes/api.php:
```
use App\Http\Controllers\AuthController;

Route::post('/register', [AuthController::class, 'register']);
Route::post('/login', [AuthController::class, 'login']);
Route::get('/auth/google', [AuthController::class, 'redirectToGoogle']);
Route::get('/auth/google/callback', [AuthController::class, 'handleGoogleCallback']);
```

7. Set Up Google OAuth Credentials
Go to Google Cloud Console → APIs & Services → Credentials.
Create an OAuth 2.0 client ID and set the callback URL:
 ``` http://your-backend-url/api/auth/google/callback ```

Add credentials to .env:
```
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URL=http://your-backend-url/api/auth/google/callback
```

8. Protect API Routes with JWT Middleware
Modify app/Http/Kernel.php:
```
protected $routeMiddleware = [
    'auth.jwt' => \Tymon\JWTAuth\Http\Middleware\Authenticate::class,
];

Now, protect routes:
Route::middleware('auth.jwt')->get('/user', function (Request $request) {
    return response()->json($request->user());
});
```

Testing Your Authentication
1. Register a User
POST /api/register
```
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "securepassword"
}
```
Response:
```
{
    "token": "JWT_TOKEN_HERE",
    "user": { "id": 1, "name": "John Doe", "email": "john@example.com" }
}
```
2. Login User
POST /api/login
```
{
    "email": "john@example.com",
    "password": "securepassword"
}
```

Response:
```
{
    "token": "JWT_TOKEN_HERE",
    "user": { "id": 1, "name": "John Doe", "email": "john@example.com" }
}
```
3. Google Sign-In
Redirect: GET /api/auth/google
Callback: GET /api/auth/google/callback
The response will contain the JWT token.

This setup ensures: ✅ JWT-based authentication for persistent logins
 ✅ Quick sign-up using Google OAuth
 ✅ User account merging based on email



