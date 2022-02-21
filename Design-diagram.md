This is a summary of how this repository obtains the Points Shop information from the Steam API:

```
 -----------------------                                                                             -------------------
|   Background Viewer   |               -----------                                                 | Steam Points Shop |
| (Steam Card Exchange) |              | Steam API |----------------------                          |    Search page    |
 -----------------------                -----------                       |                          -------------------
           |                                  ^                           |                                  ^
           |                                  |                           |                                  |
           V                                  |                           V                                  |
 [ Scrape app information --------> [ Send request URL's          [ Process Steam  -----------> [ Store Points Shop information
    from page contents ]              for the Steam API ]           API responses ]                 about apps in local file ]

```