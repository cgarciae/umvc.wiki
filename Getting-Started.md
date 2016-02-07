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