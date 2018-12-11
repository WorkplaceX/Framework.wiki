WorkplaceX is a public open source framework. Companies using this framework typically host their internal source code and  business logic in a private git repository and reference to this public repository.

## Public and Private Repository
This documentation differentiates between
* **Public repository** (Meaning public WorkplaceX framework. Typically not modified by end company.)
* **Private repository** (Meaning private company repository with internal business logic. Modified and developed.)

## Reference the Framework Code
Reference the publicly hosted WorkplaceX framework from the the private company repository with **git submodule**. To get started clone the [ApplicationStart](https://github.com/WorkplaceX/ApplicationStart) repository to your private companies repository. It contains already the correct setup of the **git submodule** link to the framework.

All source code in the folder "Framework" is code coming from the open source framework.

## Update WorkplaceX Code
In order to update to the latest WorkplaceX verson just go into the folder "Submodule" and type "git pull" on command line.

```cmd
cd Framework
git pull
```

Now recompile.
