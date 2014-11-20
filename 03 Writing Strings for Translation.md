Introducing translations for your app, a process which runs in parallel with on-going development (in larger teams), you might start to hit issues with conflicts: renamed resource IDs, removed resource IDs, added resources, and modified resources.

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

- **Change the value**. When the translations come back, the translations for "movies_hint_search" will be incorrect (they won't mean "Search...").
- **Add a new key-value**. We can add a new key-value pair, which will just be _not-translated_ until the next time we send  strings to be translated. This is fine, but what do we call the new key? `movies_hint_search_new`?

Instead of using TMDb, we decide to switch to a different provider, ABCd. What do we do?

- **Change the value**. Same issue as above but with the additional issue of our key referring to the wrong provider.
- **Add a new key-value**. This seems reasonable, we can add `abcd_attribution : "powered by ABCd"`

The dev lead makes the decision to move to a single-Activity model (he cray). What do we do?

- **Change the key**. `activity_movie_label` doesn't make sense anymore. It should be something like `screen_movie_label`. If we change the ID, then there'll be a conflict when the translations come back.
- **Add a new key**. We can add `screen_movie_label : @string/activity_movie_label`. Then the translation works, nothing breaks, and we stop referring to the activity where there isn't one. But this means that we'll be dependent on this resource with some legacy-name.
- **Add a new key-value**. We could add a new key with the same value. This works, but we'd need to send it off for translation.
