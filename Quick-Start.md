
1. **Choose Your Local Development Tool:**

   Select your preferred local development tool, such as [Laragon](https://github.com/leokhoa/laragon),[Laravel Herd](https://herd.laravel.com), XAMPP, WAMP, or any other tool that suits your needs.

   ### Version Requirments ###
   - PHP version 8.2+
   - MYSQL version 8.0+


2. **Configure Your Environment:**

   Update your `.env` file with the correct database credentials.

3. **Install Dependencies:**

   Run the following command to install the required dependencies using Composer:

   ```bash
   composer install
   ```

4. **Migrate and Seed the Database:**
    Initialize and seed the database with default data using:
    ```bash 
    php artisan migrate --seed
    ```

    Now, your project is ready for use. You can use the postman collection provided in the repo to start playing with the API. If you've run the seed command, log in with the provided credentials. Customize and expand your application as needed.