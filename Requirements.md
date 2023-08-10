# 1. Managing lists

*  1.1) As an author, I want to create lists of items with custom properties to keep track of my collections.
*  1.2) As an author, I want to create, update, and delete items on my lists.
*  1.3) As an author, I want to browse my lists and see their items.
*  1.4) As an author, I want to have an overview of lists I created.
*  1.5) As an author, I want to be able to delete my empty lists.
*  1.6) As an author, I want to be able to archive my lists that are not empty, so they can be no longer modified or seen in the overview, but data is preserved.
*  1.7) As an author, I want to see a list of read-only archived lists.
*  1.8) As an author, I want to be able to unarchive an archived list to be able to work with it again.

# 2. Tracking state

*  2.1) As an author, I want to define enumerations and use them as state properties on list items, switching between states freely.
*  2.2) As an author, I want to use predefined enumerations in my lists to save time on configuration.
*  2.3) As an author, I want to customize predefined enumerations when applying to my lists.
*  2.4) As an author, I want to create predefined enumerations —- from scratch and by customizing an existing enumeration, predefined or list-specific.

# 3. Configuring lists

* 3.1) As an author, I want to configure properties of list items to have control over which fields are recorded and displayed.
  * a. Properties can be of the following type: text, image, URL, date, enumeration.
  * b. Properties have a label and possibly other visual attributes if appropriate (e.g. icon, placeholder text, hint).
* 3.2) As an author, I want to see my configured items nicely formatted in a hardcoded view template.
* 3.3) As an author, I want to annotate configured properties to choose where they are displayed in the hardcoded view template.
* 3.4) As an author, I want to choose from ready to use preconfigured lists or use them as a starting point for my custom property configuration.
* 3.5) As an author, I want to choose an existing list I created as a starting point for my new list and possibly configure properties further.
* 3.6) As an author, I want to change property configuration (list schema) any time during or after a list’s creation and have control over data migration.

# 4. Working with lists

* 4.1) As an author, I want to filter list items on a logical combination of the states of their enumeration fields to hide items that do not meet criteria. I want to select states I want to see and combine different enumeration fields using AND, OR, and grouping, e.g. progress in “Not Started”, “Abandoned” AND (popular = “popular” OR fun = “fun”).
* 4.2) As an author, if I change state that would cause an item to disappear because of a current filter, I want the item to stay visible for a while and indicate it will go away, so I have a cool-down period to revert my changes.
* 4.3) As an author, I want to search text across all fields of:
  * a. Currently filtered (visible) items on my list,
  * b. All items on my list.
* 4.4) As an author, I want to sort items on my list based on selected fields, in a selected order.

# 5. Synchronize across devices

* 5.1) As an author, I want to synchronize my data across all devices, on which I have the app installed.

# 6. Export data

* 6.1) As an author, I want to export all my lists with their definitions into common data formats: CSV, Excel, Numbers, JSON

# 7. Share lists

* 7.1) As an author, I want to share my read-only list via a web link.
* 7.2) As an author, I want to control which items are displayed on a shared list via state filter described in #4.1.
* 7.3) As an author, I want to control which properties are displayed for items on a shared list.
* 7.4) As an author, I want to revoke my web link to my shared list.
* 7.5) As an author, I want to see my currently shared lists to have an overview.
* 7.6) As an observer, I want to see a read-only list shared with me via a web link on any platform in a web browser.

# 8. Analytics

* 8.1) As the app owner, I want to see how features are used by users and collect statistics, without gathering any personal data.
* 8.2) As a user, I want to be aware of what data is being collected about me.
* 8.3) As a user, I want to opt out at any time from behavior tracking and collection of statistics and have an option to opt in again.
* 8.4) As the app developer, I want to see errors that happen in production to identify them without user feedback and possibly fix them.

# Ideas for later

* Workflows (state machines)
* Item collection methods (search, image capture, sharing…)
* Integration with external databases, information providers
* Categories managed by author (e.g. must see films, featured, popcorn, curated recommendations)