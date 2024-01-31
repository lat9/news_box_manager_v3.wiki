The storefront processing for the **News Box Manager** provides:

1. Two (2) separately locateable sideboxes.
2. An `all_articles` page, where all active articles are displayed.
3. An `article` page, where the detailed content of a single article is displayed.

## Sidebox Display

Two storefront sideboxes (`news_box_sidebox` and `news_box_sidebox2`) are provided, enabling your store display different content types (using the admin's **Tools->Layout Boxes Controller**).  The sidebox configuration is controlled by the plugin's configuration settings:

![sidebox_configuration](https://github.com/lat9/news_box_manager_v3/assets/2685585/b9dbf8ec-588a-4265-9e2e-ec381dea3306)

Each sidebox can have a different layout, one of:

| List | GridTitleDate | GridTitleDateDesc |
| ---- | ---- | ---- |
|  ![List' format](https://github.com/lat9/news_box_manager_v3/assets/2685585/11e3abad-5553-4969-aca4-65031082a505)  | !['GridTitleDate' format](https://github.com/lat9/news_box_manager_v3/assets/2685585/4239032d-e960-48eb-bd6e-b426fefe3197) | !['GridTitleDateDesc' format](https://github.com/lat9/news_box_manager_v3/assets/2685585/58ccff8f-69af-454d-974f-2d13816abab4) |


## "All Articles" Display

The `all_articles` page (`news_archive` for plugin versions prior to 3.0.0), displays a running list of (er) all articles currently active for the store.  Its method of display is controlled by the plugin's configuration settings:

!["All Articles" configuration settings](https://github.com/lat9/news_box_manager_v3/assets/2685585/ae75075a-d3fe-4b12-90b4-43cbaeef51d8)

If the _Display Mode_ is set to `Table`, the listing displays similar to:

![All Articles, using Table format](https://github.com/lat9/news_box_manager_v3/assets/2685585/a69e7681-e475-4234-9dd1-6506078612eb)

When the _Display Mode_ is set to `Listing`, the _Date Format_ also comes into play.  For an `MdY` date:

![All Articles, Listing format with MdY dates](https://github.com/lat9/news_box_manager_v3/assets/2685585/313a8699-444a-4966-a652-af1230a7f04f)

or for a `short` date:

![All Articles, Listing format with short dates](https://github.com/lat9/news_box_manager_v3/assets/2685585/7435cbea-678c-4981-adce-1bef2006f097)

In any case, clicking on an article's detailed link results in the `article` page (previously `more_news`) is displayed with the article's full content.
