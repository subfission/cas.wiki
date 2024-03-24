Installation of this package is through the same standard of all composer packages.  You have a choice of either locking onto a version number or using the master version.

If you would like to learn more about the standards I use for version labeling, please review the Standards page in the wiki.


Typical Installation
==
Require this package using composer from command line in your Laravel project directory:

    $ composer require "subfission/cas":"^4.0"

All supported Laravel releases perform package auto-discovery. The service provider will be discovered and run as part of this process.

Add the middelware to your Kernel.php file or leverage your own:

	'cas.auth'  => 'Subfission\Cas\Middleware\CASAuth::class',
	'cas.guest' => 'Subfission\Cas\Middleware\RedirectCASAuthenticated::class',
*NOTE: I provided this sample middleware for your usage.  If you need a more custom solution, create your middleware and modify these paths accordingly.*

Now publish the configuration file:

    $ php artisan vendor:publish

**_NOTE: this step can be omitted after version 5.4._

Configuration
==
Edit the cas.php configuration file after you publish it, with your server's settings.  

Read the comments in the config file for further help.
