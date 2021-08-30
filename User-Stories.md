### Deleting Pages

* As a logged in user, I want to be able to delete my Page by clicking a Delete button associated with the Page when I am viewing the page list.
  * When I'm on the `/pages` page:
    * I can click "Delete" to permanently delete a Page I have made.
      * So that when I realize I no longer need an old Page, I can remove it to visually declutter my page list.

## Lists

### Viewing Lists

* As a logged in user, I want to be able to view a selection of the Lists associated with a given Page.
    * While on the `/pages/:id` page
        * Clicking on a List title will redirect me to that List with all of its items.
            * So that I can easily access the items contained within a List, or start adding items to said List.

### Create Lists

* As a logged in user, I want to be able to create new Lists.
  * While on the `/pages/:id` page
    * I can click a button that allows me to create a new List with a name of my choosing
      * So that I can clearly organize my similar items into one location.

### Updating Lists

* As a logged in user, I want to be able to edit the name of my List by clicking an edit button associated with the List when I am viewing a given Page.
  * When I'm on the `/pages/:id` page:
    * I can click "Edit" to make a change to the name of the List I have made.
      * So that I can fix any errors I make in naming my List.

### Deleting Lists

* As a logged in user, I want to be able to delete my List by clicking a Delete button associated with the List when I am viewing a given Page.
  * When I'm on the `/pages/:id` page:
    * I can click "Delete" to permanently delete a List I have made.
      * So that when I realize I no longer need an old List, I can remove it to visually declutter my Page.

### Items
* `View`
    * As a logged in user, I want to be able to view all of the item associated with a given List.
        * So that I can see all of my similar notes recorded in one location

* `Create`
    * As a logged in user, I want to add new Items to Lists.
        * While on the `/lists/:id` page
            * I can click a button that allows me to create a new Item with the content of my choosing
                * So that I can record information I would like to remember or use in the future
* `Update`
    * As a logged in user, I want to be able to edit the content of an Item by clicking an edit button associated with the Item when I am viewing a given List.
    * When I'm on the `/lists/:id` page:
        * I can click "Edit" to make a change to the content of the Item I created.
            * So that I can fix any errors I make in naming my List.
* `Delete`
    * As a logged in user, I want to be able to delete my Item by clicking a Delete button associated with the Item when I am viewing a given List.
  * When I'm on the `/lists/:id` page:
    * I can click "Delete" to permanently delete an Item I have made.
      * So that when I realize I no longer need an old Item, I can remove it to visually declutter my List.
