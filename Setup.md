If you haven't already, add the ComputerPlus.dll to your project as a reference. This allows you to access Computer+'s API.

It is imperative that both Computer+ and your project are in the same application domain so that they can communicate appropriately. How would you go about doing that? Easy! Just follow [Albo1125's API guide](http://www.lcpdfr.com/forums/topic/60902-using-albo1125s-apis/).

While following the guide, you may find [this wrapper class](https://github.com/PieRGud/ComputerPlus/blob/master/API%20Example/ExampleCallout/ComputerPlusWrapperClass.cs) to come in handy. 
Special thanks to Albo for taking the time to make this!

Another thing to note - when checking if Computer+ is running (because you should be checking!), ensure the minimum version is 1.3.0.0. If you do not do that, anyone with Computer+ 1.2.2.0 or lower will crash.

Once you have completed this step, you may continue to the next section.