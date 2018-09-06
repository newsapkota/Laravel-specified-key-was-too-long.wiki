Add the following code in AppServiceProvider.php i.e project_root/app/Providers/AppServiceProvider.php

and import Schema as:
use Illuminate\Support\Facades\Schema; 

After importing Schema, add this line of code inside boot() method:
Schema::defaultStringLength(191); 

//problem was solved