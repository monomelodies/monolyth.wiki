Surprisingly, most MVC frameworks get views utterly wrong. The view is _not_ the template; MVC theory states that the view is itself responsible for collecting that data it needs to display.

In and of itself, Monolyth does not force you to use anything in particular as a view.

So, views should be classes, and in Monolyth the view system is implemented in the Improse module. Clone or download it into `./vendor`.

Improse views are of course callable so can be injected into states:

    <?php

    // ...code as before...
    use improse\View\HTML;
    // ...code as before...

    $router->state('home', '/', function() {
        $view = new HTML;
        return $view;
    });

Note that the callable associated with a state can return a callable; when run, it will be called until it can be called no more. This allows you to chain stuff in a fancy way as we'll see later.

The example app we're going to be building will be about our book collection (I love books!), so let's create a more specific home view for that. In the file `/path/to/site/home/View.php`:

    <?php

    namespace home;
    use improse\View\HTML;

    class View extends HTML
    {
        public function __invoke()
        {
            parent::__invoke();
            echo "Welcome to my book collection.";
        }
    }

Now, while it's perfectly legal to write all your HTML in the __invoke method, obviously that's not very practical. We're going to use an HTML template for that. Monolyth does _not_ come with any kind of templating system, since PHP is perfectly capable of handling that itself. Replace the `echo` statement from above with this:

    include 'home/default.php';

...and in that file add some HTML:

    <!doctype html>
    <body>Welcome to my book collection.</body>

Except for the extra headers `improse\View\HTML::__invoke` sets for you, we might just as well have directly included this file in our state. In fact, for views not needing any additional data this could be a perfectly fine strategy!

Just to show an example (we'll get to more useful usages of views later), let's set the message to be displayed in the view's constructor:

    public function __construct()
    {
        $this->message = 'Welcome to my book collection.';
    }

...and in the template:

    <body><?=$this->message?></body>

This is an extremely simple example, but it shows how views collect and pass their data. If you choose to use any other templating system (Twig or Smarty, for instance) just make your views extend some base view that loads the required stuff.

For convenience, instead of including you can use Improse's special `_exports` member:

    $this->_exports = ['message'];

If _exports is set, all local variables listed in the array will be available as variables in the template:

    <body><?=$message?></body>

This is mostly supplied because typing `$this->` over and over again is boring.