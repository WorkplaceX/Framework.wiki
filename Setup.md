WorkplaceX is a public open source framework. It contains no business logic. Companies using the framework typically host their source code and their business logic in a private git repository.

## Public and Private Repository
This documentation differentiates between
* **Public repository** (Meaning public WorkplaceX framework. Code can not be changed.)
* **Private repository** (Meaning private company repository with business logic. Can be changed.)

## Reference the Framework Code
Reference the publicly hosted WorkplaceX framework from the the private company repository is done with **git submodule**. To get started clone the [ApplicationStart](https://github.com/WorkplaceX/ApplicationStart) repository to your private companies repository. It contains already the correct setup of the **git submodule** link to the framework.

All source code in the folder "Submodule" is code coming from the open source framework.

## Update WorkplaceX Code
In order to update to the latest WorkplaceX verson just go into the folder "Submodule" and type "git pull" on command line.

```cmd
cd Submodule
git pull
```

Now recompile.
