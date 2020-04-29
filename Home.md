Welcome to the Code Controller library wiki!

The below topics will guide you through all of the different control types and general features you need to be aware of.  
  
Table of Contents:  
[Prerequisites](https://github.com/yokiano/code_controller/wiki#prerequisites)  
[Controllers](https://github.com/yokiano/code_controller/wiki#controllers)  
[Dynamic Label and Plotter](https://github.com/yokiano/code_controller/wiki#dynamic-label-and-plotter)  

## Prerequisites  

### Installation 
Before the fun begins you will need to include the code controller library in your project. 
The easiest way to do it is using Gradle which involves copying and pasting of only few lines of code.  
  
**Using gradle with kotlin script (build.gradle.kts file):**
```kotlin
repositories {
	// …
  jcenter()	// <- needed due to internal dependencies
  maven(url = "https://dl.bintray.com/yokiano/my-tools")
}

dependencies {
	// ...
  implementation("yokiano","code-controller", "0.0.1")
}
```
 
**Using gradle with groovy script (build.gradle file):**
```groovy
repositories {
	// …
  jcenter()	// <- needed due to internal dependencies
  maven url = ‘https://dl.bintray.com/yokiano/my-tools’
}

dependencies {
	// ...
  implementation ‘yokiano:code-controller:0.0.1’
}
```  

If you are not using gradle, the jar file is available for manual download from [Bintray repository](https://bintray.com/yokiano/my-tools/code-controller), just make sure to use the latest version.

### Extending your class
The preferred way to use the code controller API is to extend the class that you are working on with the helper class _CCAware_. After doing so you can freely use any of the API functions in that class.
```kotlin
class MyClass : CCAware {
   val someNumber = ccDouble("some slider")
}
```

If you are not able to extend your class, you can invoke any of the API function by referring to the CodeController object (kotlin singleton).
```kotlin 
fun main() {
  val someNumber = CodeController.ccDouble("some slider")
}
```  

*for simplicity sake, in the rest of the wiki we will assume the CCAware method is used.  

## Controllers:  

An example of controller declaration (in this case a slider) -  
``` ccDouble("mySlider") { range = 3.0..10.0 } ```    
A declaration of a gui controller consists of the following parts - (1) the controller type function which is ccDouble in the above case, (2) the ID of the controller which is the first function argument. each unique ID represents a single controller. (3) an optional configuration block with additional parameters, in the above case it defines the range of the slider value.
  
Each controller has an optional fallback value which will be returned from the declaring function in case the code controller panel is inactive (Panel can be disabled from the top left corner using the power button). 
Let's examine all of the different control types and their configuration parameters.
 
1. ### Slider - _ccDouble()_
   1. Returns a Double value between the defined range.
   1. Arguments:
      1. ID string (required)
      1. fallback value (optional). default is _0.0_ .
   1. Configuration Parameters 
      1. range (ClosedFloatingPointRange<Double>) - determines the slider range.
      1. default (Double) - determines the initial value on startup (in case no value is already saved in local conf file, explained in the local conf section)
   1. Full example and use case:
      ```kotlin
         val someNumber = ccDouble("sliderID", fallback = 3.0) {  
         range = 3.0..10.0 
         default = 5.8
         }
         magicallyCreateACircle(radius = someNumber)
      ```  
1. ### Toggle - _ccBool()_
   1. Returns a Boolean value according to the button state
   1. Arguments:
      1. ID string (required)
      1. fallback value (optional). default is _true_.
   1. Configuration Parameters 
      1. default (Boolean) - determines the initial value on startup (in case no value is already saved in local conf file, explained in the local conf section)
   1. Full example and use case:
      ```kotlin
         if (ccBool("Decide If") {default = false}) {
            // Do something
         }           
      ```  
1. ### **XY Controller (2D Vector) - _ccVec2()_**
   1. Returns a kotlin _Pair_ type according to the controller X/Y coordinates.
   1. Arguments:
      1. ID string (required)
      1. fallback value (optional). default is _Pair(0.0,0.0)_.
   1. Configuration Parameters 
      1. setRange(xMin: Double, yMin: Double, xMax: Double, yMax: Double) - determines the most left top and right bottom corner values. 
      1. default (Pair<Double,Double>) - determines the initial value on startup (in case no value is already saved in local conf file, explained in the local conf section)
   1. Full example and use case:
      ```kotlin
      ccVec2("my element position") {  
         setRange(1.0,0.0,6.0,2.0)  
         default = Pair(1.0,0.0)
      }.apply {  
          placeYourElementAt(this.first,this.second)
      }
      ```  

## Dynamic Label and Plotter  
Code Controller includes two additional tools to help debugging and understanding your software behavior - XY-Plotter and Dynmic label. 

### Dynamic Label: _ccInfo()_
Easily display the value of a variable or expression in a "live" manner, the value is updated each time the _ccInfo()_ function is called.  
Usage - ```ccInfo("Label Title", "${SomeVariable}") ```  
Note: The ID should be unique. Declaring 2 different labels with the same ID will create overrides between the 2 labels.  
  
### Plotter: _ccPlot()_  
Instantly creates a simple XY-line-chart that plots a desired XY coordinate.  
Basic Usage - 
```kotlin
ccPlot("line title",xValue, yValue)  // (supported value type is only _Double_ at the moment)
``` 

  
To limit the amount of visible data points you can use the _howMany_ argument. for example ```howMany = 100``` will result that only the last 100 data points will be visible in the line chart.  
_howMany_ Usage Example:  
```kotlin  
ccPlot("only last 100", seconds, magnitude, howMany = 100) 
```  
  
**Note:**  
Sometimes the interval between function calls to _ccPlot()_ or _CCinfo()_ are too short and can cause the dynamic label value to flicker too fast or the plotter line chart to be overwhelmed with data to a point that it is not readable.
In those cases, you can use an argument named _reduceCalls_, that will take a number between 0 to 1 and will use probability to reduce the amount of function calls that actually counts as "real".  
Usage Example:  
```kotlin
ccInfo("label title", "${someExpression}" , reduceCalls = 0.8)
ccPlot("line title", xValue, yValue, howMany = 150, reduceCalls = 0.8)
```  
The above example will reduce/disregard 80% of the function calls to ccInfo and ccPlot.
