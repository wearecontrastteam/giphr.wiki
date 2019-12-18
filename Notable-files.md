## Frontend

#### Blade files

Layout
[resources/views/layouts/app.blade.php](https://github.com/wearecontrastteam/giphr/blob/master/resources/views/layouts/app.blade.php)

Nav
[resources/views/partials/nav.blade.php](https://github.com/wearecontrastteam/giphr/blob/master/resources/views/partials/nav.blade.php)

Welcome page
[resources/views/welcome.blade.php](https://github.com/wearecontrastteam/giphr/blob/master/resources/views/welcome.blade.php)

Login page
[resources/views/auth/login.blade.php](https://github.com/wearecontrastteam/giphr/blob/master/resources/views/auth/login.blade.php)

Timeline page
[resources/views/timeline.blade.php](https://github.com/wearecontrastteam/giphr/blob/master/resources/views/timeline.blade.php)

#### Vue files

Setup

[resources/js/app.js](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/app.js)

[resources/js/bootstrap.js](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/bootstrap.js)

Vue components

[resources/js/components/Modal.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/Modal.vue) (seems to be unused)

[resources/js/components/ProfileSettingsAvatar.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/ProfileSettingsAvatar.vue)

[resources/js/components/NewGiph.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/NewGiph.vue)

ProfileSettingsAvatar & NewGiph both create a GiphySearch

[resources/js/components/GiphySearch.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/GiphySearch.vue)

GiphySearch creates many ImgResults

[resources/js/components/ImgResult.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/ImgResult.vue)

[resources/js/components/GiphTimeline.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/GiphTimeline.vue)

GiphTimeline creates many Giphs

[resources/js/components/Giph.vue](https://github.com/wearecontrastteam/giphr/blob/master/resources/js/components/Giph.vue)

#### CSS

[resources/sass/app.scss](https://github.com/wearecontrastteam/giphr/blob/master/resources/sass/app.scss)

## Backend

#### Controllers

[app/Http/Controllers/ProfileController.php](https://github.com/wearecontrastteam/giphr/tree/master/app/Http/Controllers/ProfileController.php)

[app/Http/Controllers/TimelineController.php](https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Controllers/TimelineController.php)

https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Controllers/Api/GiphController.php

https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Controllers/Api/UserController.php

#### Migrations

https://github.com/wearecontrastteam/giphr/blob/master/database/migrations/2014_10_12_000000_create_users_table.php

https://github.com/wearecontrastteam/giphr/blob/master/database/migrations/2019_11_30_125038_create_giphs_table.php

https://github.com/wearecontrastteam/giphr/blob/master/database/migrations/2019_11_30_125150_create_likes_table.php

https://github.com/wearecontrastteam/giphr/blob/master/database/migrations/2019_12_01_115457_add_handle_to_users_table.php

#### Models

https://github.com/wearecontrastteam/giphr/blob/master/app/Giph.php

https://github.com/wearecontrastteam/giphr/blob/master/app/Like.php

https://github.com/wearecontrastteam/giphr/blob/master/app/User.php

https://www.twilio.com/blog/add-facebook-twitter-github-login-laravel-socialite

#### Eloquent Resources

https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Resources/Giph.php

https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Resources/Like.php

https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Resources/User.php

#### Middleware

https://github.com/wearecontrastteam/giphr/blob/master/app/Http/Middleware/Onboarded.php

## Other notes

Laravel Socialite integration:

https://github.com/wearecontrastteam/giphr/blob/master/app/SocialIdentity.php: SocialIdentity model

https://www.twilio.com/blog/add-facebook-twitter-github-login-laravel-socialite

Giphy search is based on:

https://codepen.io/Fortyseven/pen/GjVxLx