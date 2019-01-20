![jesta developer](https://user-images.githubusercontent.com/27515937/50386008-80d27900-06e7-11e9-9c57-f5918c6667cf.png)
# Main Activity
In the beginning, there were Activities. And, for a while, things were good. Before Android 3.0, Activities were essentially God objects that oversaw large chunks of what happened in our applications.

Jesta based on the “One-Activity-Multiple-Fragments” philosophy, or simply the Fragment Navigation Pattern, where every screen in the application is a full screen Fragment and all or most of these fragments are contained in one Activity.
This approach not only simplifies how the navigation is implemented, but it has much better performance and consequently offers a better user experience.

# Life Cycle
Starts in app launch.
Ends when app closed.