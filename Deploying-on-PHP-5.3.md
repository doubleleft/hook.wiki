It's possible to downgrade hook's code to support PHP 5.3 version using [php-code-downgrade](https://github.com/endel/php-code-downgrade) tool.


1. Download and install hook:

   ```
   git clone https://github.com/doubleleft/hook.git
   cd hook
   composer install
   cd ../
   ```

2. Install the tool in your build server:

   ```
   git clone https://github.com/endel/php-code-downgrade.git
   cd php-code-downgrade
   composer install
   ```

3. Run the tool against hook directory to downgrade it's core and vendor features to 5.3. It's important that you have run `composer install` to install hook's dependencies before this step.

   ```
   ./php-code-downgrade ../hook
   ```

You're ready to rock on PHP5.3 servers.