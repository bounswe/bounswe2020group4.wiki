# Notes on development:

## Branching:
If you want to open a new branch for a new feature, open it from android-dev branch.
``` android-dev-<new_feature_name>```

## Adding new Fragment:

 1-) Create your fragment classes under **com.cmpe352group4.buyo.ui** . You can use **com.ui.ExampleFragment.kt** as template. Obey the convention **< YourClassName >Fragment**

 2-) Change class name with your class name.

 3-) Change
   ```
        companion object { 

            fun newInstance() = ExampleFragment() 

        }
```
to 
   ```
        companion object { 

            fun newInstance() = < yourClassName >() 

        }
```

4-) Create your xml file under **res.layout**. Obey the convention **fragment_< yourfeature >.xml** You can use **fragment_example.xml** as template.

5-) Delete ```tools:context=".ui.fragment.ExampleFragment"``` or address your class instead.

6-) Change 
```
return inflater.inflate(R.layout.fragment_example, container, false)
```
to 
```
return inflater.inflate(R.layout.fragment_< yourfeature >, container, false)
```
7-) Add the following lines to the file called **FragmentBuilderModule.kt** under the **com.cmpe352group4.buyo.dependencyinjection** directory.
```
@ContributesAndroidInjector
    abstract  fun contribute< yourClassName >(): < yourClassName >
```