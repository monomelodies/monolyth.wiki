Clone or download the Monolyth repository into a directory in your include_path. Our recommended location is `/path/to/site/vendor/monolyth`, but the vendor directory name is really just a convention – it makes sense to stuff all you external repositories in submodules in their own directory. If you want to call it `/path/to/site/slartibartfast/monolyth`, we're fine with that too.

Now `require` the bootstrapper:

    <?php

    require_once 'monolyth/bootstrap.php';

...and you're good to go. That was easy, right?

PHP and `include_path`s
-----------------------

Monolyth and its autoloading system rely heavily on PHP's `include_path` feature. By smartly setting our `include_path` we can automatically let PHP favour overrides and extensions over library paths. This removes the need for, as found in many PSR-4 autoloader examples, to "register" all kinds of paths. You can still do that if you like (and in fact, sometimes you must to allow other frameworks' autoloaders to play nice), but ideally you shouldn't have to.

The `include_path` Monolyth recommends is, in order of precendence with the first being the most important:
1. The public root of your site; let's call it `/path/to/site/httpdocs`. Of course a public path is not the recommended place to put code files, but some hosts or other frameworks will force you to;
2. The private root of your site; let's call it `/path/to/site`. This is where the code for your project should live. For a multi-site project (e.g. a bunch of dating sites each aimed at their own niche, but sharing most of their code) you would ideally have a layout like `/path/to/account/site1.com/httpdocs` and split this step into `/path/to/account/site1.com` and next `/path/to/account`;
3. The path to your libraries. Essentially, a library is defined as "anything that is not specific to your project". They could be written by you or somebody else, that doesn't matter, the point is they're shared code. We personally like to use `/path/to/account/vendor`, but as long as it's in your `include_path` you can call it what you like;
4. (Optionally) something like `/usr/share/php` for system-wide includes.

Now, you can say something like `include 'monolyth/OverrideMe.php';` and it will be included from your project if available, otherwise from one of the other `include_path`s.

Naming conventions
------------------

The autoloader defined in the bootstrapper is PSR-4 compliant, but with an extension. Any fully lowercased namespaces are considered to optionally be a special "submodule name".

Consider the following. We have the Monolyth module cloned, and want to create a submodule for it. Let's say we want something to deal with user accounts in a generic way that we can reuse across our applications. Of course, we could just call it "user", but since it is going to depend on Monolyth and use parts of it, we want to couple this module tighter. So, we'd like to have its code live under the namespace monolyth\user to signify this.

We now have two problems:
1. We still have to name our module "user" for sites like GitHub, which is again pretty generic;
2. We can't clone into the monolyth directory in `./vendor` since it's not actually a part of Monolyth.

We could simply not care about problem one, and mitigate problem two by placing `monolyth\user` somewhere else than in `./vendor`. Both are not real solutions.

By treating the lowercased namespaces up to the first CamelCased namespace in a class name as a special "submodule" name, the autoloader tries to load it from a directory named after the lowercased namespaces join with a hyphen. If not found, it also tries the "normal" name (so you can still use subnamespaces inside modules that don't adhere to this principle). So a monolyth\user\Some/Class would be attempted to get loaded from the following locations:

* `monolyth-user/Some/Class.php`
* `monolyth/user/Some/Class.php`

Now, your module-specific extensions (because that's what they really are) live alongside the base module, but as any sane listing command sorts stuff alphabetically they're still grouped for convenience.

A best practice is to only name a module as an extension if it's dependant on the parent module, hence not loosely coupled.