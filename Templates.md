With "template" in this context we do not mean an HTML template as associated with our view earlier, but a project-wide template. An extremely common use case is of course to put your header, footer and menu in a central template. Monolyth and Improse have you covered here.

The poor man's solution would be to simply include files like `/path/to/header.php` and `/path/to/footer.php` in every view or template. This works, but causes a lot of code duplication and becomes tiresome.

An alternative strategy would be to include them manually in your front controller before and after running your state. This works fine too, but would require you to set your own HTTP headers so is also not ideal.

Instead, let's define a complete template, for instance in `./template.php`:

    <!doctype html>
    <body>
        <ul>
            <li><a href="<?=$router->url('books')?>">My books</a></li>
            <li><a href="<?=$router->url('books')?>">My authors</a></li>
            <li><a href="<?=$router->url('books')?>">My publishers</a></li>
        </ul>
        {{content}}
    </body>

Now, change the `$_template` member of your view to `'template.php'`.

> Protip: extend your own TemplateView that sets this variable to avoid code duplication.

In the `__invoke` method of your view, instead of simply including the HTML template, use Improse's `forEach` method:

    public function __invoke()
    {
        parent::__invoke();
        $this->forEach('{{content}}', 'my/view/name.php');
    }

Like you'd probably expect, `forEach` simply includes the defined template _for each occurence of your placeholder_ in the actual template.