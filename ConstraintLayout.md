This document will guide you.How to build layout with constraint layout.

**Getting Started**
ConstraitLayout is allow you to build large and complex layouts with a flat view hierarchy(no nested view groups).It's more flexible than RelaytiveLayout and easier to use with Android Studio's Layout Editor.

*To define a view's position in ConstraintLayout, you need to add at least one horizontal and one vertical for the view.
Ex:
 <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

