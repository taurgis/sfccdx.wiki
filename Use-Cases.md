# Use Cases
Below you will find some use-cases to why I created this CLI tool.

> The below scenarios assume you have set up your connection with your environment.

## Backing up your metadata

When creating and updating Custom Attributes on your Objects, you want to make sure that you have a backup if someone ever deletes or modifies its properties.
<details>
  <summary markdown="span">Click here for detailed steps and commands of this scenario.</summary>
<br />

The first step is easy! In the root folder of your project execute the following command:

```powershell
sfccdx attribute:get
```

What happened? I don't pass any options to this command? Why yes! If you run it like this, it will download the Custom Attributes of all the System Objects in your environment!

Once the command has finished, you should be able to find all information regarding your objects in the following folder:

```
<project-folder>/data/meta/system-objecttype-extensions/
```

![Attributes downloaded](https://raw.githubusercontent.com/taurgis/sfccdx/master/wiki/images/all-attributes-fetched.png)

How would I put this information back on my environment (e.g., someone accidentally deleted something)? Simple, you just run this command:

```powershell
sfccdx attribute:push -o <object> -a <attribute>
```

The result should be something like this:

![Push Result](https://raw.githubusercontent.com/taurgis/sfccdx/master/wiki/images/attribute-updated.png)

_Info: For now, it is not possible to push an entire object back in one go. (Will change in the future)_
</details>