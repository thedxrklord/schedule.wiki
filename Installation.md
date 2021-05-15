1. git clone https://github.com/thedxrklord/schedule.git
2. cd schedule
3. composer install
4. npm install && npm run production
5. copy .env.example .env
6. php artisan key:generate

// Now, you need to replace db connection in .env file. Also, replace ADMINISTRATOR_EMAIL in the same file. 
After it is done run:
7. php artisan migrate