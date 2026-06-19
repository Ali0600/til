# Bundle ID vs. app name

The **app name** is the label under the icon — change it anytime. The **bundle
identifier** (`com.you.app`, reverse-DNS) is the permanent technical ID Apple uses to
identify the app. You can edit it freely until the app's first upload to App Store
Connect; after that it's locked to that app record forever (a new ID = a new app,
losing the old listing's testers/history).

**Why it came up:** Setting up the grocery-helper TestFlight build — picked a
name-free reverse-DNS id, `com.groceryhelper.app`. It's internal (users never see
it), so it doesn't need to match the display name and survives any rename.

**Takeaway:** Pick a name-independent bundle ID *before* the first upload; rename the
app as often as you like afterward.
