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

Go back to Unity and create and empty GameObject, name it `App`, attach a `RectTransform`and a `Startup` component to it. Save the current scene as `app` under `/App`.

You can now press play! You'll notice that a `hello-world(Clone)` GameObject is instantiated it the hierarchy under `App`. Also, if you look at the console you'll see "Hello MVC" among other logs. Congratulations, you created your first `uMVC` app. While basic, what you just did is the core of every `uMVC` application.

### Doing something more interesting using DI
Most of you at this point might be unimpressed so lets do something more interesting, lets create a simple counter by modifying the current example.

First modify your `HelloWorldPresenter` a little like this

```
private int n;
public IRouter router { get; private set; }

[PostInject]
public void Constructor(IRouter router, IRequest request)
{
    this.router = router;

    n = (int)request.body;
    print(n);
}

public void Start()
{
    router.GoTo
    (
        url: path,
        body: n + 1
    );
}
```
Notice that now your are expecting an `IRouter` and an `IRequest`, don't worry about how to get them, they'll be automatically provided for you. uMVC uses Zenject to provide you with the dependencies you need. From an architecture point of view this is a mayor benefit: you can avoid using static variables to communicate, your code becomes testable, and you don't have to go about searching for dependencies manually.

You can also request a `DiContainer`, an `IResponse` and most probably all the other Presenters, Elements, Controllers, and Services you might create.

Finally, modify your `Init` method on the `Starup` script to also pass in a body
```
public override void Init(IRouter router, DiContainer container)
{
    router.GoTo
    (
        url: HelloWorldPresenter.path,
        body: 0
    );
}
```

If you press play you should now see a huge number of logs. The hierarchy also goes a bit crazy since you are creating and destroying many`hello-world` GameObjects under `App` very fast.

By now you should start seen the benefits of this kind of approach. I'll name a few

1. Views are transient. This means that if you can get to a successful initial state once, you are very much guaranteed that you'll always be able to get there. This is mainly because `Presenters` are always destroyed/created when switching views, so a presenter **cannot** hold state between different requests simply because its not the same one.
1. Your presenters can be parameterized by the function requesting it. You can use the `parameters` and `body` parameters of the `IRouter.GoTo` method to pass around information.
1. You can create basic self-contained components and create views by composing them. This is done by simply requesting the components (`Presenters`, `Elements`, `Controllers`, `Services`) on your `Constructor` method.