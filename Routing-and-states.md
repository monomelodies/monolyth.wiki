Reroute is the Monolyth routing module. It aims to be an extremely flexible router, which does exactly what it says: route a URI to a callable, or generate a URI usable in for instance `<a href>` from a state name. For full documentation, see the [module pages](https://github.com/monomelodies/reroute/), but let's just add a route to get you started. For larger projects with many routes you'll want to place these in a separate file that probably includes other files, but for now let's just add a single one to our `index.php`, which will act as our front controller.

First, of course clone or download the Reroute module into your `./vendor` folder (or wherever you placed it). Then, add an `index.php`:

    <?php

    use reroute\Router;

    // ...include Monolyth Bootstrap...
    require_once 'monolyth/Bootstrap.php';

    $router = new Router;
    $router->state('home', '/', function() {
        echo "Hello world!";
    });
    $state = $router->resolve($_SERVER['REQUEST_URI']);
    $state->run();

We're not going to explain to you how to setup a webserver, but assuming you have it running under `http://localhost/` you should now be able to visit that URL and see a friendly greeting.

Since the third argument to `Router::state` is a callable, you can put anything in there as long as PHP can call it. For instance, it could be:

    $controller = new Some\Other\Framework\HomeController;
    $router->state('home', '/', [$controller, 'indexAction']);

You can add as many states as you like, as long as their names are unique. Whenever you reuse a name, it will override the old state (which might actually be useful sometimes).