### Add a popup menu to the main menu

Having a toast displayed when the user clicks on the menu icon is not very useful. Since this will be a part of the Chuck Norris Jokes project, I would like to have a popup menu from which I can select the categories of jokes I want to get.

In this step I will implement a popup menu which will be shown when the user taps on the previously created categories menu in the `AppBar`. The popup menu will have to options in it and a toast will be displayed indicating which option has been chosen.

Since the options in the popup menu will be created based on the response from the Chuck Norris Jokes API (so dynamically), I will create the popup menu and it's options in code.

#### Create the popup menu

The popup menu will be created as a response of a user click on the categories menu in the `AppBar`. Therefore we will create the code in the `onOptionsItemSelected` function for the menu.

At the end of the Main Activity class, create a function that will add a popup menu with the following code:
```kotlin
private fun createPopupMenu(item: MenuItem) {
    PopupMenu(this, this.findViewById(R.id.action_categories)).apply {
        menu.add("Option 1")
        menu.add("Option 2")
        show()
    }
}
```
**Note:** When writing the code above I had a small problem because I wrote the constructor of the popup menu as follows:
```kotlin
PopupMenu(this, item.actionView)...
```
When running the code I got an error saying that `MenuPopupHelper cannot be used without an anchor`. I googled the error and I found that the code should have been written as in the latter version.

We have our function that creates the popup menu, but it is never called. Modify the `onOptionsItemSelected` function to call the new created function:

```kotlin
override fun onOptionsItemSelected(item: MenuItem) = when (item.itemId) {
    R.id.action_categories -> {
        createPopupMenu(item)
        true
    }
    ...
}
```

#### Respond to actions in the popup menu

Now, it's time to respond to the user's click on the options in the popup menu. Change the code as follows:

* save the main activity context in order have it available in the click listener callback. At the beginning of the `MainActivity` class add:
```kotlin
class MainActivity : AppCompatActivity() {
    private var context = this // added

    override fun onCreate(savedInstanceState: Bundle?) {
    ...
    }
    ...
}
```
* add a click listener for the items in the popup menu:
```kotlin
private fun createPopupMenu(item: MenuItem) {
    PopupMenu(this, this.findViewById(R.id.action_categories)).apply {
        // add from here...
        setOnMenuItemClickListener {
            Toast.makeText(context, "You clicked on: ${it.title}", Toast.LENGTH_SHORT).show()
            true
        }
        // to here.
        menu.add("Option 1")
    ...
}
```

If you run the app now, a toast will be displayed indicating which option was selected.