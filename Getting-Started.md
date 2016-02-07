### Setup project
First create this folder structure on your unity project.

```
- Assets
  - App
    - Presenters
      - Presenters
    - Prefabs
      - Resources
        - presenters
  - Lib
    - uMVC
```
*Note:* The nested `Presenters` folder might seem redundant but it makes once you add more kind of presenters. See folder structure for more information.

Now download or clone the files from this repository into `/Assets/Lib/uMVC`. Your project should look like this

```
- Assets
  - App
    - Presenters
      - Presenters
    - Prefabs
      - Resources
        - presenters
  - Lib
    - uMVC
      - Atoms
      - CSharpPromises
      - JsonFx
      - RektTransformExtensions
      - Zenject
      - uMVC
```

### Create a presenter
Then create the file `HelloWorldPresenter.cs` inside `/App/Presenters/Presenters`. Then copy this code inside

```c#
using uMVC.Metadata;
using Zenject;
using uMVC;

namespace MyApp.Presenters
{
    [Presenter(path)]
    public class HelloWorldPresenter : MVCPresenter
    {
        public const string path = "hello-world";

        [PostInject]
        public void Constructor()
        {
            print("Hello MVC");
        }

        public override void OnDestroy()
        {
            
        }
    }
}

```
Congratulations, you created your first presenter! You can't use it just yet however, first you need to define a prefab for it.

### Create the presenters prefab
Next go to Unity and do the following

1.  Create an empty GameObject and name it `hello-world`. This name is very important because it has to match the `path` variable on your presenter. 
1. Attach the `HelloWorldPresenter` component onto the `hello-world` GameObject on your scene.
1. Finally save it as a prefab under `/App/Prefabs/Resources/presenters`.

Now delete this game object from your scene.

### Create an App

Under `/App` create `Startup.cs`, this will be the starting point of your app. Now add the following code

```
using Zenject;
using MyApp.Presenters;
using uMVC;

namespace MyApp
{
    public class Startup : App
    {
        public override void Configure(IApplication app, DiContainer container)
        {

        }

        public override void Init(IRouter router, DiContainer container)
        {
            router.GoTo
            (
                url: HelloWorldPresenter.path
            );
        }

        public override void OnDestroy()
        {

        }
    }
}
```

At the moment you aren't doing much yet in here except for using the provided router to go to the `HelloWorldPresenter` via its `path` variable. The uMVC router is very much like the AngularJS router, you use it to go to another view and optionally past it some `parameters` and maybe a `body` object. See the Router page for more information.

### Wrapping Up