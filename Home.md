Welcome to the rest_countries_api_fementor wiki!

------

### high level thoughts on light vs dark theme org

* app level state (use context) should track whether user chose light vs dark theme

* sass global should store styles for background color and font color (skim to see if there are major other items that change; maybe border colors)

   * different style for dark vs light

* use something like classnames to conditionalize styles
