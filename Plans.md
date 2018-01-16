📚 **TO DO**

* ~Database: email should be primary key~ :white_check_mark: 
* Front-end: implement footer (with author names)
* ~Create Professor~ :white_check_mark: 
* ~Create Student~ :white_check_mark: 
* View lessons from database for user
* ~Create lessons as Admin~:white_check_mark: 
* ~Create lessons as Professor~:white_check_mark: 
* Create lessons as Student
* Password double check
* Read response and tell user (email already exists, wrong password or username etc.)

🐛 **Bugs**

* After refreshing AdminDashboard or ProfessorMainPage, pages are not accessible anymore

* ~Should check access token every time something is deleted/created in Laravel controller~ :white_check_mark:
Fixed by djolf94 and NZivkovic94
```
    public function yourMehtod(Request $request)
    {
        $clientUser = new Client();
        $which_user_is_this = $clientUser->request('GET', 'http://localhost/PVEB17_Platform_for_learning_Serbian/laravel/public/api/user', [
            'headers' => [
                'Authorization' => $request->header('Authorization')
            ]
        ]);

        $response_body = $which_user_is_this->getBody();
        $string_response_body = (string)$response_body;
        $response_array = explode(",", $string_response_body);
        foreach ($response_array as $response_array_element) {
            $response_array_element_array = explode(":", $response_array_element);
            if (strpos($response_array_element_array[0], 'id_user') !== false)
                $id_user_int = intval($response_array_element_array[1]);
        }

        $idObject = [
            'id_administrator' => $id_user_int,
        ];

        $clientRole = new Client();
        $what_role_this_user_has = $clientRole->request('POST', 'http://localhost/PVEB17_Platform_for_learning_Serbian/laravel/public/api/isAdmin', [
            'json' => $idObject
        ]);

        $role_bool_body = $what_role_this_user_has->getBody();
        $string_role_bool_body = (string) $role_bool_body;

        if( $string_role_bool_body == "true") {
            /*
             * Here you would do all things you wanted to do in this method
             * as admin cus here we know that you are admin
             * And then you have to return response in json format to Vue.js
             */
        }
        else {
            return response()->json([
                'isAdmin' => "Nisi admin"
            ]);
        }
    }
```
*If you want to check if someone is professor just change id_administrator to id_professor in $idObject
and change $clientRole request route to -||-/isProfessor

*You have to include this in controller
```

use App\Http\Controllers\Controller;
use GuzzleHttp\Client;
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\StreamInterface;
use Illuminate\Http\Response;
use Illuminate\Http\Request;

```

Send data from Vue.js like this  (example of deleting lesson)
```
this.$http.post('http://localhost/PVEB17_Platform_for_learning_Serbian/laravel/public/api/deleteLesson',
                    {
                        id_lesson: this.lessonId,

                    },
                    {
                        headers: {
                            'Authorization': 'Bearer ' + localStorage.getItem('token'),
                        }
                    }
                ).then(response => {
                    console.log(response)
                });
```