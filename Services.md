Services are Monolyth's way of dealing with lists of models. Some frameworks offer stuff like the following:

    <?php

    $foo = FooModel::find($id);

We think this is stupid. A Model should represent a single entity of something. To retrieve models, the calling code is abstracted away into so-called Services. Essentially, speaking in database terms, the distinction is as follows: Models do UPDATE and DELETE, and Service do SELECT and INSERT - everything where you don't have an instance yet. The idea here is that you'll normally do either one or the other (show a list of Foo Models, or display a single one for updating), and rarely both at the same time. No need to have all that code floating around!