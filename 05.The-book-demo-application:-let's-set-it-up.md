Now we have some basics in place we can start actually building our demo application. We're going to showcase our book collection. Books have authors and publishers, so we're going to need some database tables to store stuff (the SQL is MySQL dialect, but we trust you'll be smart enough to change it to something else):

    CREATE TABLE author (
        id INTEGER NOT NULL PRIMARY KEY AUTO_INCREMENT,
        name VARCHAR(64) NOT NULL
    ) ENGINE='InnoDB' DEFAULT CHARSET='UTF8';

    CREATE TABLE publisher (
        id INTEGER NOT NULL PRIMARY KEY AUTO_INCREMENT,
        name VARCHAR(64) NOT NULL
    ) ENGINE='InnoDB' DEFAULT CHARSET='UTF8';

    CREATE TABLE book (
        id INTEGER NOT NULL PRIMARY KEY AUTO_INCREMENT,
        author INTEGER NOT NULL,
        publisher INTEGER NOT NULL,
        title VARCHAR(128) NOT NULL,
        year_acquired INTEGER NOT NULL,
        INDEX(author),
        INDEX(publisher),
        CONSTRAINT FOREIGN KEY(author) REFERENCES author(id) ON DELETE RESTRICT,
        CONSTRAINT FOREIGN KEY(publisher) REFERENCES publisher(id) ON DELETE RESTRICT
    ) ENGINE='InnoDB' DEFAULT CHARSET='UTF8';

With that in place, add some authors, publishers and books so we'll have something to play with. We're also going to define a few states:

- A state listing all books;
- A state for a single book;
- A state listing all authors;
- A state for a single author with all her books;
- A state for all publishers;
- A state for a single publishing with all books _and_ authors.

Whew. The routes for the 'all' states should be obvious, so let's instead focus, by way of example, on the route for a single book. This is going to contain a parameter in the URL that tells us which book it is.

    <?php

    // ...code as before...
    $router->state('book', '/books/(\d+)/', function($id) use($router) {
        $view = new book\Book/View($router, $id);
        return $view;
    });

Note how we added a regular expression in the URL, which then gets passed to the state. Awesome! We're also going to pass in the router to the book view, since we'll need it later to generate URLs.

Now, let's implement the book view in `./book/Book/View.php`:

    <?php

    namespace book/Book;
    use improse\View\HTML;
    use PDO;
    use reroute\Router;

    class View extends HTML
    {
        protected $_template = 'book/default.php';
        protected $_exports = ['router', 'book', 'author', 'publisher'];

        public function __construct(Router $router, $id)
        {
            $this->router = $router;
            $db = new PDO(...connection...);
            $stmt = $db->prepare("SELECT * FROM book WHERE id = ?");
            $stmt->execute([$id]);
            $this->book = $stmt->fetch(PDO::FETCH_ASSOC);
            $stmt = $db->prepare("SELECT * FROM author WHERE id = ?");
            $stmt->execute([$this->book->author]);
            $this->author = $stmt->fetch(PDO::FETCH_ASSOC);
            $stmt = $db->prepare("SELECT * FROM publisher WHERE id = ?");
            $stmt->execute([$this->book->publisher]);
            $this->publisher = $stmt->fetch(PDO::FETCH_ASSOC);
        }
    }

The hard dependency on `PDO` is of course not nice, but we'll get to that later - it's not important right now. We can now add our `book/default.php` template:

    <h1><?=$book['title']?></h1>
    <h2>By <a href="<?=$router->url('author', ['id' => $author['id']])?>"><?=$author['name']?></a></h2>
    <h3>Published by <a href="<?=$router->url('publisher', ['id' => $publisher['id']])?>"><?=$publisher['name']?></a></h3>
    <p>I acquired this title in <?=$book['year_acquired']?></p>

Note how we use the `Router`'s `url` method to generate the link to other pages. We could have hardcoded those, but that's bad practice since if you ever decide to change the URLs you'd have to also edit all your templates.

We'll leave it as an excercise for the reader to implement something similar for authors and publishers. A good naming scheme would be something like `book\Author\View` and `book\Publisher\View`.