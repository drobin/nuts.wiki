Before version 0.6.0, the _nuts_ tool compiled its plugin permanently. It couldn't be changed. With version 0.6.0 the _nuts_ tool uses a plugin system. Different backends can be used with the tool. A backend plugin is a binary file that needs to be built additionally. Next, it needs to be configured for _nuts_ and attached to a container.

In this example we use the _nuts-directory_ plugin. It is included with the _nuts_ project and has also been used in versions < 0.6.0. This means that all existing containers can still be used.

## 1.1 Install the required binaries

Here we simply use `cargo install` to install the _nuts_ tool and the _nuts-directory_ plugin.

```
cargo install nuts-tool
cargo install nuts-directory --features=plugin
```

For the _nuts-directory_ crate, the `plugin` feature must be activated in order for the plugin to be activated.

## 1.2 Use _nuts_ from Docker

There is a Docker image that can be used to try out _nuts_. Details can be found [here](Docker).

## 2. Configure the _nuts-directory_ plugin

The plugin must be configured for the _nuts_ tool:

```
nuts plugin add directory --path nuts-directory
```

* Here `directory` is the name of the plugin. You can this identifier to identify the plugin.
* `nuts-directory` is the path to the executable file previously installed.

## 3.1 Create a container

When creating a container, you have to specify the plugin:

```
nuts container create sample --plugin=directory
```

This creates a container with the name _sample_, which uses the _directory_ plugin.

## 3.2 Prepare an existing container

Containers created before version 0.6.0 can easily be connected to the plugin system.

```
NUTS_CONTAINER=sample nuts container attach directory
```

This command attaches the _directory_ plugin to the _sample_ container.
