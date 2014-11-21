When introducing translations for your app, a process which often runs in parallel with on-going development, you might start to hit issues with conflicts: renamed resource IDs, removed resource IDs, added resources, and modified resources.

## A working example
I'll use [SeriesGuide](https://github.com/UweTrottmann/SeriesGuide) because:

- there's a decent number of string resources
- the original `strings.xml` is in English
- there already seems to be a process for translations using [Crowdin](https://crowdin.com/)
- the screens are pretty and make this post pretty by association

Let's take the Movies screen as a base:

<center>
  <img src="strings_pre.png" alt="screenshot of SeriesGuide on the Movies screen" width="240px" />
</center>

All the visible text that should be included as string resources are highlighted:

<center>
  <img src="strings_highlighted.png" alt="screenshot of SeriesGuide on the Movies screen" width="240px" />
</center>

(There's more text on this page, e.g. when you click on the overflow menu and in the navigation drawer but this is enough to demonstrate.)

Consider the first approach, which is to use a single `strings.xml` for all English string resources (`ID : "value"`):

    activity_movie_label : "Movies"
    movies_tab_label_search : "Search"
    movies_tab_label_watchlist : "Watchlist"
    movies_tab_label_collection : "Collection"
    movies_hint_search : "Type a movie title"
    tmdb_attribution : "powered by TMDb"

Now we send this off to be translated and in the meantime, we continue working.

The copy writer has asked for the hint in the searchbox to be changed to "Search...". What do we do?

- **Change the value**. When the translations come back, the translations for "movies_hint_search" will be for the old version (without the ellipses)
- **Add a new key-value**. We can add a new key-value pair, which will just be _not-translated_ until the next time we send  strings to be translated. This is fine, but what do we call the new key? `movies_hint_search_new`? We could call it `movies_hint_search_ellipses` but this is information we don't need/want to leak to the usage of this string in our layouts.

Instead of using TMDb, we decide to switch to a different provider, ABCd. What do we do?

- **Change the value**. Same issue as above but with the additional issue where the key is referring to the wrong provider (it'll still say `tmdb_attribution` even though it's not TMDb).
- **Add a new key-value**. This seems reasonable, we can add `abcd_attribution : "powered by ABCd"`

The dev lead makes the decision to move to a single-Activity model (he cray). What do we do?

- **Change the key**. `activity_movie_label` doesn't make sense anymore. It should be something like `screen_movie_label`. If we change the ID, then there'll be a conflict when the translations come back.
- **Add a new key**. We can add `screen_movie_label : @string/activity_movie_label`. Then the translation works, nothing breaks, and we stop referring to the activity where there isn't one. But this means that we'll be dependent on this resource with some legacy-name.
- **Add a new key-value**. We could add a new key with the same value. This is fine and it'll just be _not-translated_ until the next time we send strings to be translated.

<center>
  <img src="strings_chillout.gif" alt="The Dude from The Big Lebowski shakes his head" />
</center>

"Just take it easy man."

<center>
  <img src="strings_amItheonlyone.jpg" alt="Walter from The Big Lebowski cocks his gun" />
</center>

**"AM I THE ONLY ONE AROUND HERE THAT GIVES A &#42;&#42;&#42;&#42; ABOUT THE RULES?"**

## There must be a better way!

<center>
  <img src="better_way.gif" alt="Ridiculous picture of someone doing something ridiculous" />
</center>

Let's have multiple resource files for strings. We should separate them into two types of files:
- `strings.xml` has all the literal values
- `strings-xyz.xml` only has string resources for [screen or component] XYZ and only has references to `strings.xml` (no literal values)

Some rules:
- literals for text that a user will see should only exist in `strings.xml`
- these resources should have keys which describe the value, even if it's ridiculous like `movies : "Movies"`, and _not_ `movies_title : "Movies"`
- when you need strings for screen XYZ, create a resource file, `strings-xyz.xml`. Add a resource with an ID that describes the _context_, and use a reference to a string in `strings.xml` as the value.

Instead of `strings.xml`:

    activity_movie_label : "Movies"
    movies_tab_label_search : "Search"
    movies_tab_label_watchlist : "Watchlist"
    movies_tab_label_collection : "Collection"
    movies_hint_search : "Type a movie title"
    tmdb_attribution : "powered by TMDb"

We'll have `strings.xml`:

    movies : "Movies"
    search : "Search"
    watchlist : "Watchlist"
    collection : "Collection"
    type_movie_title : "Type a movie title"
    powered_by_tmdb : "powered by TMDb"

and `strings-movies.xml`:

    movies_activity_label : @string/movies
    movies_tab_label_search : @string/search
    movies_tab_label_watchlist : @string/watchlist
    movies_tab_label_collection : @string/collection
    movies_hint_search : @string/type_movie_title
    tmdb_attribution : @string/powered_by_tmdb

## Making changes

Now we've sent `strings.xml` off to be translated, let's make those changes again.

- The copy writer has asked for the hint in the searchbox to be changed to "Search...".
- Instead of using TMDb, we decide to switch to a different provider, ABCd.
- The dev lead makes the decision to move to a single-Activity model (he still cray).

We can add new resources to `strings.xml` without incident (they'll not be translated though):

    movies : "Movies"
    search : "Search"
    watchlist : "Watchlist"
    collection : "Collection"
    type_movie_title : "Type a movie title"
    powered_by_tmdb : "powered by TMDb"
    search_with_ellipses : "Search..."
    powered_by_abcd : "powered by ABCd"

and our `strings-movies.xml` can be changed willy-nilly; it is not affected by the translation process:

    movies_screen_label : @string/movies
    movies_tab_label_search : @string/search_ellipses
    movies_tab_label_watchlist : @string/watchlist
    movies_tab_label_collection : @string/collection
    movies_hint_search : @string/type_movie_title
    movies_data_source_attribution : @string/powered_by_abcd

- in `strings.xml`, I added the new resources at the bottom. You can try to organise this file, but I don't see the point; translation (management) software will often strip any comments and linebreaks out, and you should have no reason to come into this file except to add new resources.
- in the `strings-movies.xml`, I was able to delete (/rename) keys because the translation process wouldn't be affected. This enables us to refactor names to improve clarity and accurate reflect the context.

As a final step, which will differ depending on your translation technique, you'll want to periodically remove the string resources you're not using. You should coordinate with whoever is managing translations; often with translation management software, if you delete a resource locally, but not on the software, the next time you do translations, it'll send the translations back, including the resources you've deleted.

It's not just about the translation process.  I like how everything has its place, a nice order and process to things..!

<center>
  <img src="strings_demon_headmaster.jpg" alt="The Demon Headmaster looking like a boss" />
</center>
