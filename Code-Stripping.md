Because injection relies on "unused" `Construct` methods, there may be problems related to code stripping: with particular stripping settings, these methods may get removed from the final build.  
The framework should work with `Managed Stripping Level` set to `Low` out of the box.  
For other levels, you should add a `link.xml` file in the `DI` folder root that prevents the default Unity assembly (`Assembly-CSharp`) from getting stripped. If you use assembly definitions in your code, you should create extra `link.xml` files to ensure nothing would get stripped. 

In case of any problems related to code stripping, refer to the [official manual](https://docs.unity3d.com/Manual/ManagedCodeStripping.html).