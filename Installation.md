git clone https://github.com/thedxrklord/schedule.git<br>
cd schedule
composer install
npm install && npm run production
copy .env.example .env
php artisan key:generate

Now, you need to replace db connection in .env file
After it is done run:
php artisan migrate