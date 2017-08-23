WorkplaceX framework is a public open source framework. It contains no business logic. Companies using the framework typically host their source code and their business logic in a private git repository.

Reference the publicly hosted WorkplaceX framework from the the private company repository with git submodule. To get started clone the ApplicationStart repository to your private companies repository. It contains already the correct setup of the git submodule link.

All source code in the folder "Submodule" is code coming from the open source framework.

## Update to latest WorkplaceX framework.
In order to update to the latest WorkplaceX verson just go into the folder "Submodule" and type git pull.

```cmd
cd Submodule
git pull
```

Now recompile.
