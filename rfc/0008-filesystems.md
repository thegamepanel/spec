---
id: RFC-0008
title: Filesystems
status: proposed
created: 2026-09-16
decided:
depends: [ADR-0002, ADR-0003, ADR-0021, RFC-0001, RFC-0007]
updates: [RFC-0004, RFC-0005]
obsoletes: []
---

# RFC-0008: Filesystems

## Abstract

I will have the [engine](../GLOSSARY.md#engine) reach its files through named [drive](../GLOSSARY.md#drive)s, held in an
immutable [catalogue](../GLOSSARY.md#catalogue) that resolves them by name. The engine will be given three: `config`,
`data` and `cache`. A [dependency](../GLOSSARY.md#dependency) will ask for a drive by name with the `Drive` attribute.
`Paths` will keep only the locations PHP includes from. It will gain a `compiled` [root](../GLOSSARY.md#root), so that
includable output no longer shares a directory with cached content. Configuration loading will move onto the `config`
drive.

## Motivation

[ADR-0021](../adr/0021-flysystem-only.md) requires every file the
[engine](../GLOSSARY.md#engine) reads or writes to go through Flysystem, but nothing gives the engine a filesystem to
use. Configuration loading, the only part of the engine that touches a file, still reads through PHP's functions from
the paths in `Paths`.

`Paths` also has one [root](../GLOSSARY.md#root), `cache`, for two different types of file the engine will write.
Compiled templates and [module](../GLOSSARY.md#module) metadata will be included by PHP and opcached, while other
content will only be cached. Only the first type needs a real path. While the two share a root, the rule in
[ADR-0021](../adr/0021-flysystem-only.md) that keeps a path only where PHP includes would need an exception.

## Proposal

A [drive](../GLOSSARY.md#drive) will be a Flysystem `FilesystemOperator` that the [engine](../GLOSSARY.md#engine) reads
and writes through, identified by name. It stores its files through an adapter, such as the local disk, memory or object
storage. I call it a drive because, whatever its source, it is treated the same as a storage drive would be. Elsewhere
in this design, a filesystem is Flysystem's own type and nothing more.

### The given drives

The [engine](../GLOSSARY.md#engine) will be given three [drive](../GLOSSARY.md#drive)s:

| Name | Adapter | Holds |
|---|---|---|
| `config` | Local | `config.toml`, `config.d/` and the module configuration files. |
| `data` | Local | The engine's and modules' data. |
| `cache` | Local | Cached content, and never includable output. |

Each [given drive](../GLOSSARY.md#given-drive) will be constructed by whatever composes the engine and passed
to the catalogue fully formed. None will be described in configuration, and no adapter will be built from configuration.

`data` and `cache` have no consumer in the engine yet. I will give them anyway, because they are directories the
engine already names. Adding them later would mean revisiting every place a catalogue is constructed. There is no
composition root yet, so tests will construct the drives, as they already construct `Paths`.

The given drives will exist before the catalogue that holds them. The `config` drive will be constructed before
configuration is loaded, because configuration is read through it. The catalogue will be constructed afterwards, from
the drives already built, and then bound into the container. Nothing that loads configuration will be able to ask the
catalogue for a drive, because the catalogue will not exist yet.

### Resolving a drive by name

`DriveCatalogue` will be constructed from [drive](../GLOSSARY.md#drive)s keyed by name, and will resolve them by name.
It will be the immutable half of the [registry](../GLOSSARY.md#registry) and [catalogue](../GLOSSARY.md#catalogue)
pattern from [ADR-0003](../adr/0003-sealed-catalogues.md), with no mutable half. Nothing will register a drive. A
drive will either be given when the catalogue is constructed or not exist.

```php
$drives = new DriveCatalogue([
    'config' => $config,
    'data'   => new Filesystem(new LocalFilesystemAdapter($paths->data)),
    'cache'  => new Filesystem(new LocalFilesystemAdapter($paths->cache)),
]);

$data = $drives->get('data');
```

`get(string $name): FilesystemOperator` will return the drive given under a name, and will throw when there is
none. `get()` will return Flysystem's `FilesystemOperator` itself, as [ADR-0021](../adr/0021-flysystem-only.md)
requires. No drive can therefore hand out a path, and every guarantee of Flysystem's own path handling carries through.

Whatever composes the [engine](../GLOSSARY.md#engine) will bind the catalogue into the container with an instance. Under
[RFC-0007](0007-binding-lifetimes.md), a [binding](../GLOSSARY.md#binding) that holds an instance has the `Process`
[lifetime](../GLOSSARY.md#lifetime), so every drive will live for the life of the worker. A local adapter holds no
connection and is safe to reuse that long. A remote adapter would hold one, so whatever adds the first remote adapter
will decide how long a drive lives then.

### Asking for a drive

`Drive` will be a [resolvable attribute](../GLOSSARY.md#resolvable-attribute), and `DriveResolver` the
[resolver](../GLOSSARY.md#resolver) paired with it, as [RFC-0001](0001-dependency-injection-container.md) describes. A
[dependency](../GLOSSARY.md#dependency) typed `FilesystemOperator` and marked with `Drive` will receive the
[drive](../GLOSSARY.md#drive) given under the attribute's name:

```php
public function __construct(
    #[Drive('data')] private FilesystemOperator $data,
) {}
```

`DriveResolver` will take the catalogue as its own dependency, and return what `get()` returns for the attribute's name.
A name with no given drive will throw `UnknownDriveException` from `get()`.

`DriveResolver` will throw `InvalidDriveDependencyException` when it is given a dependency that does not carry the
`Drive` attribute, or one that is not typed exactly `FilesystemOperator`. `DatabaseResolver` does the same under
[RFC-0003](0003-database-component.md).

### What stays a path

`Paths`, from [RFC-0005](0005-paths-value-object.md), will gain a sixth [root](../GLOSSARY.md#root). Three of its roots
will stay paths, because each is used directly rather than through a drive:

- `modules` holds the Composer project that [module](../GLOSSARY.md#module)s are installed into, because Composer
  discovery and autoloading include module classes from it.
- `compiled` holds compiled templates and module metadata, because the engine writes them for PHP to include and
  opcache.
- `logs` holds log files, because Monolog writes to them directly, and its handlers are already the abstraction over
  where a log goes.

The other three will exist only so that each [given drive](../GLOSSARY.md#given-drive) has somewhere to be rooted.
`config` will root the `config` drive, `data` the `data` drive and `cache` the `cache` drive. Nothing will read them
once the drives are constructed. They will lose their methods that join a [relative path](../GLOSSARY.md#relative-path)
onto them. `Paths` will then build a path only under the three roots that stay paths.

`compiled` will have a method joining a relative path onto it, as `modules` and `logs` do. Nothing in this design will
read or write `compiled`. Compiled templates and module metadata are its consumers, and each belongs to its own design.

Separating [compiled output](../GLOSSARY.md#compiled-output) from cached content is what will leave the rule in
[ADR-0021](../adr/0021-flysystem-only.md) without exceptions. `compiled` will be a path because
PHP includes what is written there. `cache` will be a drive because its contents are only ever read as content.

`Paths` will not be bound into the container, and nothing will resolve it at runtime. Bootstrap will use it to
construct the drives and to hand each of the three path consumers its directory.

### Configuration loading

`TomlLoader` will read through the `config` [drive](../GLOSSARY.md#drive) instead of the paths it takes today, replacing
how [RFC-0004](0004-toml-configuration-loading.md) reads files. Everything else about loading will be unchanged: the
order files are read in, how they are merged, and how each [environment variable](../GLOSSARY.md#environment-variable)
is interpolated.

`TomlLoader` will be constructed with the `config` drive, and `load()` will take nothing. It will be given the drive
directly rather than the catalogue, because configuration will be loaded before the catalogue is
constructed.

```php
$config = new Filesystem(new LocalFilesystemAdapter($paths->config));
$tree   = new TomlLoader($config)->load();
```

Every file operation the loader performs will move onto the drive. That covers checking that a directory exists,
listing its `.toml` files and reading each one. The main configuration file, the [drop-in](../GLOSSARY.md#drop-in)
directory and the [module](../GLOSSARY.md#module) configuration directory will be found at `config.toml`, `config.d/`
and `modules-enabled/` within the drive.

Each listing will include only the files directly inside its directory whose names end in `.toml` and do not start
with `.`. A hidden file will be skipped, as it is today. An AppleDouble file such as `._10-panel.toml`, left by copying
from macOS, is an example. A directory whose name ends in `.toml` will be skipped as well.

Both listings will be sorted by name after they are read. Flysystem's listing promises no order at all. The sorting
is what will keep drop-in precedence and module order the same, whatever adapter is behind the drive.

A file that cannot be read will throw `InvalidConfigException`, as it does today. The exception will name the file by
its path within the `config` drive, such as `config.d/10-panel.toml`.

### Errors

Every exception this component throws will implement `Engine\Filesystem\Contracts\FilesystemException`, a marker
contract the component defines, as `ContainerException` and `ConfigException` do for theirs. Flysystem's own marker is
`League\Flysystem\FilesystemException`.

`UnknownDriveException` will be thrown when a name has no [given drive](../GLOSSARY.md#given-drive).
`InvalidDriveDependencyException` will be thrown when `DriveResolver` is given a dependency it cannot serve.

Configuration loading will keep throwing `InvalidConfigException` when a configuration file cannot be read, parsed or
hydrated, as in [RFC-0004](0004-toml-configuration-loading.md). Where a Flysystem failure is the cause,
`InvalidConfigException` will carry Flysystem's exception as its previous exception.

A consumer given a drive will call Flysystem directly, and the exceptions it meets there will be Flysystem's own. The
path traversal and control character failures from Flysystem's path normaliser are examples.

### Out of scope

- **Remote adapters.** The first one arrives with a consumer that needs remote storage, along with the lifetime
  question it brings.

## Alternatives considered

This design rests on three ADRs. [ADR-0002](../adr/0002-parameter-attributes.md) pairs a
[resolvable attribute](../GLOSSARY.md#resolvable-attribute) with a [resolver](../GLOSSARY.md#resolver) where an instance
is selected at runtime. [ADR-0003](../adr/0003-sealed-catalogues.md) seals a mutable
[registry](../GLOSSARY.md#registry) into an immutable [catalogue](../GLOSSARY.md#catalogue).
[ADR-0021](../adr/0021-flysystem-only.md) reaches every file through Flysystem and keeps a path only where PHP
includes.

**A mutable registry sealed into the catalogue**, as configuration and the container have. I rejected this because
nothing registers a drive, so there would be nothing for a registry to collect.

**Named bindings in place of `Drive`.** Whatever composes the [engine](../GLOSSARY.md#engine) would bind each
[given drive](../GLOSSARY.md#given-drive) as a [named binding](../GLOSSARY.md#named-binding) of `FilesystemOperator`,
and a [dependency](../GLOSSARY.md#dependency) would ask for one with `Named`. Under
[ADR-0002](../adr/0002-parameter-attributes.md), named bindings suit instances known at boot, as the given drives are. I
rejected this because the container's bindings would replace the catalogue, and only the given drives would be covered.
Drives described in configuration, and drives scoped to a [module](../GLOSSARY.md#module), would still need a resolver.

**A manager class holding the catalogue.** I rejected this because, in this design, it would only forward `get()`.
What such a class usually adds, such as building drives from configuration or mounting them together, is not part of
this design.

**Naming the attribute `Filesystem`.** I rejected this because Flysystem's concrete class has the same name, and the two
would often be used in the same file.

**Accepting `FilesystemReader` and `FilesystemWriter`**, the narrower interfaces `FilesystemOperator` extends, so a
dependency that only reads could say so in its type. I rejected this because `DatabaseResolver` accepts only the exact
type under [RFC-0003](0003-database-component.md), and `DriveResolver` follows it.

**Calling each named filesystem a disk.** I rejected this because [ADR-0021](../adr/0021-flysystem-only.md) uses disk in
its literal sense, for local storage, and game server hosting uses disk for a server's own storage.

**An exception of the component's own wrapping Flysystem's failures** where the engine operates on a drive itself. I
rejected this because configuration loading is the only such operation, and it throws `InvalidConfigException`. Nothing
would throw the wrapping exception.

**Naming the marker after drives**, as `DriveException`. It would not share a name with Flysystem's marker. I rejected
this because a marker is named after its component, as `ContainerException` and `ConfigException` are.

**Keeping compiled output in `cache`.** I rejected this because the rule about where paths survive would then need an
exception for one directory that is both a path and a filesystem.

## Backwards compatibility

- `TomlLoader` will be constructed with the `config` [drive](../GLOSSARY.md#drive), and `load()` will take nothing.
  Today it is constructed with no arguments, and `load()` takes `Paths`.
- `Paths` will gain `compiled`, so everything that constructs it will supply six roots instead of five.
- `Paths` will lose `config()`, `data()` and `cache()`. Today `TomlLoader` calls `config()`, and nothing in the engine
  calls the other two.
- A directory whose name ends in `.toml`, inside the drop-in directory or the module configuration directory, will be
  skipped. Today it is listed, and reading it throws `InvalidConfigException`.
- `InvalidConfigException` thrown by `TomlLoader` will name a file by its path within the `config` drive. Today it
  names the file's path on the host.

## Open questions

## Changelog

- 2026-10-05: Reworded in the readable house style, and the project's own vocabulary linked to the glossary. The
  design is unchanged.
- 2026-11-18: Rewrote the document in full, with no change to the design.
- 2026-12-03: Named each filesystem a drive, and added the `Drive` attribute and `DriveResolver`, with the catalogue
  bound into the container. Removed `has()` and the exception that wrapped Flysystem's failures. Listings skip hidden
  files and directories, `Paths` loses the joining methods of the three drive roots, and the bootstrap order is reduced
  to the constraint this design needs. Backwards compatibility now states how `TomlLoader` and its error messages
  change, and Out of scope lists only remote adapters. Named the component's namespace, and added
  `InvalidDriveDependencyException` for a dependency `DriveResolver` cannot serve.

## Sources

- Issue [#71], Engine - Filesystems, 2026-09-03 and not edited since: every file going through Flysystem, the three
  given filesystems and their adapters, filesystems handed in fully formed with no configuration and no registry,
  `FilesystemOperator` returned rather than a wrapper, the roots that stay paths and why each one does, `compiled`
  splitting includable output from cached content, `Paths` staying unbound, and process lifetime and the remote
  adapter question.
- Issue [#72], Engine - Filesystems - Catalogue, 2026-09-03, edited on 2026-09-13 only to replace names with issue
  links: `FilesystemCatalogue` built from filesystems keyed by name, resolution by name, throwing on an unknown name,
  `data` and `cache` given without consumers, and construction by tests while there is no composition root.
- Issue [#73], Engine - Filesystems - Paths: compiled, 2026-09-03, edited on 2026-09-13 only to replace names with
  issue links: `compiled` as a sixth root with a method like its siblings, its consumers being elsewhere, and
  `Paths` remaining unbound.
- Issue [#74], Engine - Filesystems - TomlLoader migration, 2026-09-03, edited on 2026-09-13 only to replace names
  with issue links: the calls that change, sorting kept because `listContents()` promises no order, a read failure
  mapping onto the existing exception, and loading configuration with every filesystem in memory.
- `FilesystemCatalogue::has()`, the name `UnknownFilesystemException`, the component's own `FilesystemException`
  marker with Flysystem's failures wrapped where the engine performs the operation, `TomlLoader` being constructed
  with the configuration filesystem itself, and the order bootstrap constructs paths, filesystems, configuration and
  the catalogue in: first written down on 2026-09-16.
- The name drive for each named filesystem, with the catalogue and the unknown name exception renamed to
  `DriveCatalogue` and `UnknownDriveException`; `Drive` and `DriveResolver`; the catalogue bound into the container with
  an instance; dropping the exception that wrapped Flysystem's failures, which nothing threw; the listing including only
  visible files; `Paths` losing the joining methods of the three drive roots; the bootstrap order reduced to the
  constraint this design needs; and the alternatives rejected for each: first written down on 2026-11-29.
- Removing `has()`, because nothing in the design calls it and `get()` already throws on an unknown name; the
  `Engine\Filesystem` namespace; `InvalidDriveDependencyException` for a dependency `DriveResolver` cannot serve; and
  the alternative rejected for its type rule: first written down on 2026-12-03.

[#71]: https://github.com/thegamepanel/panel/issues/71
[#72]: https://github.com/thegamepanel/panel/issues/72
[#73]: https://github.com/thegamepanel/panel/issues/73
[#74]: https://github.com/thegamepanel/panel/issues/74
