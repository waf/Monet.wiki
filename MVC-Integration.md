**MVC Integration – `Option<T>` ModelBinder**

Provides Option<T> support in MVC actions.

```csharp
public class OptionModelBinderProvider : IModelBinderProvider
{
    public IModelBinder GetBinder(Type modelType)
    {
        if(!modelType.IsGenericType || modelType.GetGenericTypeDefinition() != typeof(Option<>))
            return null;

        Type typeParameter = modelType.GetGenericArguments().First();
        Type modelBinderType = typeof(OptionModelBinder<>).MakeGenericType(typeParameter);

        var modelBinder = Activator.CreateInstance(modelBinderType);

        return (IModelBinder)modelBinder;
    }
}

public class OptionModelBinder<T> : DefaultModelBinder 
{
    public override object BindModel(ControllerContext controllerContext, ModelBindingContext bindingContext)
    {
        var someType = bindingContext.ModelType.GetGenericArguments().First();
        var option = typeof(Option<>).MakeGenericType(someType);

        var value = bindingContext.ValueProvider.GetValue(bindingContext.ModelName);
        
        object someObject = value != null
            ? value.ConvertTo(someType)
            : BindComplexType(controllerContext, bindingContext, someType);

        if (someObject != null)
        {
            // Option.Some
            return Activator.CreateInstance(option, someObject);
        }

        // Option.None
        return Activator.CreateInstance(option);
    }

    private object BindComplexType(ControllerContext controllerContext, ModelBindingContext bindingContext, Type modelType)
    {
        // create empty model
        var model = this.CreateModel(controllerContext, bindingContext, modelType);

        ModelBindingContext customBindingContext = new ModelBindingContext();
        customBindingContext.ModelMetadata = ModelMetadataProviders.Current.GetMetadataForType(() => model, modelType);
        // todo: support prefix?
        //customBindingContext.ModelName = "...";
        customBindingContext.ModelState = bindingContext.ModelState;
        customBindingContext.ValueProvider = bindingContext.ValueProvider;

        //do the binding. this will also validate and put the errors into the ModelState for us.
        IModelBinder binder = this.Binders.GetBinder(modelType);
        model = binder.BindModel(controllerContext, customBindingContext);
        return model;
    }
}
```

Include the above source file in your project, then register the Provider in Global.asax.cs:

```csharp
ModelBinderProviders.BinderProviders.Add(new OptionModelBinderProvider());
```

Note: it appears that non-required value types (like `Option<int>`) should be declared as nullable (e.g. `Option<int?>) in order to be properly databound to Option.Some(int) or Option.None.