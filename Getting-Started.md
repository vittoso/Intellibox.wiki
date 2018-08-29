# Getting Started

The first thing you need to do is add a reference to the Intellibox assemlby.

[[/images/addreference.jpg|ALT=addreference.jpg]]
addreference.jpg

Once you add the reference, the next thing you need to do is create a class and have the class implement the interface as seen in the next example.

At this time we require that you return an IEnumerable<object> so for the example, you will see a cast operation. .Net 3.0-3.5 does not support generic types declared in the xaml code.

Note: As of RC1, you no longer need to cast to an IEnumerable<object>, the return type is now IEnumerable. This way you can return anything from a Linq Query to a collection of stuff.

[[/images/addclassandmethod.jpg|ALT=addclassandmethod.jpg]]

Once you create your provider, you will then need to expose it for data binding purposes. In the example below we created an example using the form as the model. If you were using MVVM, you would declare this in your model view and change the bindings accordingly.

[[/images/createprovider.jpg|ALT=createprovider.jpg]]


You will then need to create a reference in your xaml as seen in this example.

[[/images/addreferencetoxaml.jpg|ALT=addreferencetoxaml.jpg]]


You may now use the Intellibox in your xaml code as seen in this example. The greatest feature about Intellibox is you have the ability to bind to one column, but display a different column. These columns are DisplayedValueBinding and SelectedValueBinding.

Please see the help file for complete usage information.

[[/images/createxaml.jpg|ALT=createxaml.jpg]]
